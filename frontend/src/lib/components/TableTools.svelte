<script lang="ts">
	import { onMount } from 'svelte';
	import type { Session } from '@supabase/supabase-js';
	import { personagens, turnoAtualId } from '$lib/stores/gameStore';
	import { diceOverlay } from '$lib/stores/diceOverlayStore';
	import { chatMensagens } from '$lib/stores/chatStore';
	import { mergeCampaignMessages } from '$lib/utils/campaignChatState';
	import { loadMessages, rollDice } from '$lib/services/eventApi';
	import {
		getCombat,
		rollSceneInitiative,
		rollTokenInitiative,
		setCombat,
		setTokenInitiative
	} from '$lib/services/sceneApi';
	import { connectSceneSocket, type SceneSocket } from '$lib/services/sceneRealtime';
	import { rulerMode, type RulerMode } from '$lib/stores/tableToolsStore';
	import { appLocale } from '$lib/stores/locale';
	import { QUICK_DICE_SIDES, quickDiceExpression } from '$lib/utils/quickDice';
	import RpgIcon from '$lib/components/RpgIcon.svelte';

	let {
		campaignId,
		sceneId,
		session,
		isGM
	}: { campaignId: string; sceneId: string; session: Session; isGM: boolean } = $props();
	let initiativeOpen = $state(false);
	let toolsOpen = $state(false);
	let diceOpen = $state(false);
	let pingArmed = $state(false);
	let activeMapTool = $state<'layers' | 'areas' | 'barriers' | null>(null);
	let rolling = $state(false);
	let diceQuantity = $state('1');
	let activeTokenId = $state<string | null>(null);
	let selectedTokenId = $state<string | null>(null);
	let rollingInitiative = $state(false);
	let sceneSocket: SceneSocket | null = null;
	let combatants = $derived([...$personagens].sort((a, b) => b.iniciativa - a.iniciativa));
	let parsedDiceQuantity = $derived(
		quickDiceExpression(4, diceQuantity) ? Number(diceQuantity) : null
	);
	let diceQuantityError = $derived(
		parsedDiceQuantity === null
			? $appLocale === 'en'
				? 'Enter a whole number from 1 to 100.'
				: 'Informe um número inteiro de 1 a 100.'
			: ''
	);
	async function syncCombat() {
		try {
			const combat = await getCombat(session, sceneId);
			activeTokenId = combat.activeTokenId;
			const values = new Map(combat.initiatives.map((item) => [item.tokenId, item.initiative]));
			$personagens = $personagens.map((token) =>
				token.persistedId && values.has(token.persistedId)
					? { ...token, iniciativa: values.get(token.persistedId)! }
					: token
			);
		} catch (error) {
			console.error('Falha ao carregar turno:', error);
		}
	}
	$effect(() => {
		$turnoAtualId = combatants.find((token) => token.persistedId === activeTokenId)?.id ?? null;
	});
	onMount(() => {
		sceneSocket = connectSceneSocket(
			session,
			sceneId,
			() => void syncCombat(),
			undefined,
			undefined,
			undefined,
			undefined,
			undefined,
			undefined,
			() => void syncCombat()
		);
		void syncCombat();
		return () => {
			sceneSocket?.close();
			sceneSocket = null;
		};
	});

	async function roll(expression: string) {
		if (rolling) return;
		rolling = true;
		try {
			const event = await rollDice(session, campaignId, expression);
			const result = event.payload as {
				expressao: string;
				dados: number[];
				modificador: number;
				total: number;
			};
			$chatMensagens = mergeCampaignMessages($chatMensagens, [
				{
					id: String(event.id),
					autor: event.author,
					texto: '',
					tipo: 'rolagem',
					detalhesRolagem: result
				}
			]);
			sceneSocket?.publishChatUpdated();
			$diceOverlay = {
				expression: `${event.author} · ${result.expressao}`,
				notation: result.expressao,
				total: result.total,
				dice: result.dados,
				nonce: String(event.id)
			};
		} finally {
			rolling = false;
		}
	}
	function rollQuickDie(sides: (typeof QUICK_DICE_SIDES)[number]) {
		const expression = quickDiceExpression(sides, diceQuantity);
		if (!expression) return;
		void roll(expression);
	}
	async function nextTurn() {
		if (!combatants.length) return;
		const current = combatants.findIndex((token) => token.id === $turnoAtualId);
		const next = combatants[(current + 1) % combatants.length];
		if (!next.persistedId) return;
		const combat = await setCombat(session, sceneId, next.persistedId);
		activeTokenId = combat.activeTokenId;
		if (combat.message) $chatMensagens = await loadMessages(session, campaignId);
		sceneSocket?.publishCombatUpdated();
	}
	async function endCombat() {
		const combat = await setCombat(session, sceneId, null);
		activeTokenId = combat.activeTokenId;
		if (combat.message) $chatMensagens = await loadMessages(session, campaignId);
		sceneSocket?.publishCombatUpdated();
	}
	async function rollAllInitiative() {
		if (!isGM || rollingInitiative) return;
		rollingInitiative = true;
		try {
			const result = await rollSceneInitiative(session, sceneId);
			const values = new Map(result.tokens.map((token) => [token.id, token.initiative]));
			$personagens = $personagens.map((token) =>
				token.persistedId && values.has(token.persistedId)
					? { ...token, iniciativa: values.get(token.persistedId)! }
					: token
			);
			for (const token of result.tokens) {
				const dice = token.initiativeRolls?.length ? token.initiativeRolls : [token.initiative];
				diceOverlay.set({
					expression: `${token.name} · iniciativa${token.initiativeAdvantage ? ' · vantagem' : ''}`,
					notation: `${dice.length}d20`,
					total: token.initiative,
					dice
				});
			}
			$chatMensagens = await loadMessages(session, campaignId);
			sceneSocket?.publishCombatUpdated();
		} finally {
			rollingInitiative = false;
		}
	}
	async function rollOwnInitiative(token: (typeof combatants)[number]) {
		if (isGM || !token.isOwned || !token.persistedId || rollingInitiative) return;
		rollingInitiative = true;
		try {
			const result = await rollTokenInitiative(session, sceneId, token.persistedId);
			$personagens = $personagens.map((item) =>
				item.persistedId === result.tokenId ? { ...item, iniciativa: result.initiative } : item
			);
			diceOverlay.set({
				expression: `Iniciativa${result.advantage ? ' · vantagem' : ''}`,
				notation: `${result.rolls?.length ?? 1}d20${result.bonus ? `${result.bonus >= 0 ? '+' : ''}${result.bonus}` : ''}`,
				total: result.initiative,
				dice: result.rolls?.length ? result.rolls : [result.roll]
			});
			$chatMensagens = await loadMessages(session, campaignId);
			sceneSocket?.publishTokenUpdated({ tokenId: result.tokenId });
		} finally {
			rollingInitiative = false;
		}
	}
	async function selectTurn(tokenId: string | undefined) {
		if (!isGM || !tokenId) return;
		const combat = await setCombat(session, sceneId, tokenId);
		activeTokenId = combat.activeTokenId;
		if (combat.message) $chatMensagens = await loadMessages(session, campaignId);
		sceneSocket?.publishCombatUpdated();
	}
	async function setInitiative(id: number, tokenId: string | undefined, value: string) {
		const initiative = Number(value);
		if (!Number.isFinite(initiative) || !tokenId || !isGM) return;
		$personagens = $personagens.map((token) =>
			token.id === id ? { ...token, iniciativa: initiative } : token
		);
		try {
			await setTokenInitiative(session, sceneId, tokenId, initiative);
			sceneSocket?.publishCombatUpdated();
		} catch (error) {
			console.error('Falha ao salvar iniciativa:', error);
		}
	}
	function selectForMovement(tokenId: string) {
		selectedTokenId = tokenId;
		window.dispatchEvent(new CustomEvent('maismorras:select-map-token', { detail: tokenId }));
	}
	function setRulerMode(mode: RulerMode) {
		rulerMode.set(mode);
	}
	type TableToolPanel = 'ruler' | 'initiative' | 'dice';
	function togglePanel(panel: TableToolPanel) {
		const wasOpen =
			panel === 'ruler' ? toolsOpen : panel === 'initiative' ? initiativeOpen : diceOpen;
		toolsOpen = false;
		initiativeOpen = false;
		diceOpen = false;
		if (wasOpen) return;
		window.dispatchEvent(new CustomEvent('maismorras:close-map-tools'));
		if (panel === 'ruler') toolsOpen = true;
		if (panel === 'initiative') initiativeOpen = true;
		if (panel === 'dice') diceOpen = true;
	}
	function toggleMapTool(tool: 'layers' | 'areas' | 'barriers') {
		toolsOpen = false;
		initiativeOpen = false;
		diceOpen = false;
		window.dispatchEvent(new CustomEvent('maismorras:map-tool', { detail: tool }));
	}
	function togglePing() {
		window.dispatchEvent(new CustomEvent('maismorras:toggle-map-signal'));
	}
	function closePanels() {
		toolsOpen = false;
		initiativeOpen = false;
		diceOpen = false;
		activeMapTool = null;
	}

	onMount(() => {
		const closeHandler = () => closePanels();
		const pingStateHandler = (event: Event) => {
			pingArmed = (event as CustomEvent<boolean>).detail;
		};
		const mapToolStateHandler = (event: Event) => {
			activeMapTool = (event as CustomEvent<'layers' | 'areas' | 'barriers' | null>).detail;
		};
		const selectedTokenHandler = (event: Event) => {
			selectedTokenId = (event as CustomEvent<string | null>).detail;
		};
		window.addEventListener('maismorras:close-table-tools', closeHandler);
		window.addEventListener('maismorras:map-signal-state', pingStateHandler);
		window.addEventListener('maismorras:map-tool-state', mapToolStateHandler);
		window.addEventListener('maismorras:map-token-selection-changed', selectedTokenHandler);
		return () => {
			window.removeEventListener('maismorras:close-table-tools', closeHandler);
			window.removeEventListener('maismorras:map-signal-state', pingStateHandler);
			window.removeEventListener('maismorras:map-tool-state', mapToolStateHandler);
			window.removeEventListener('maismorras:map-token-selection-changed', selectedTokenHandler);
		};
	});
</script>

<div class="table-tools" aria-label={$appLocale === 'en' ? 'Table tools' : 'Ferramentas da mesa'}>
	<div class="tool-group">
		<button
			class:active={toolsOpen}
			aria-expanded={toolsOpen}
			aria-label={$appLocale === 'en' ? 'Area ruler' : 'Régua'}
			onclick={() => togglePanel('ruler')}
			title={$appLocale === 'en' ? 'Area ruler' : 'Régua de área'}
			><RpgIcon name="ruler" size={22} /></button
		><button
			class:active={initiativeOpen}
			aria-expanded={initiativeOpen}
			aria-label={$appLocale === 'en' ? 'Initiative' : 'Iniciativa'}
			onclick={() => togglePanel('initiative')}
			title={$appLocale === 'en' ? 'Initiative' : 'Iniciativa'}
			><RpgIcon name="initiative" size={22} /></button
		><button
			class:active={diceOpen}
			aria-expanded={diceOpen}
			aria-label={$appLocale === 'en' ? 'Dice' : 'Dados'}
			onclick={() => togglePanel('dice')}
			disabled={rolling}
			title={$appLocale === 'en' ? 'Dice' : 'Dados'}><RpgIcon name="dice-stack" size={24} /></button
		>
		{#if isGM}<button
				class:active={activeMapTool === 'layers'}
				aria-expanded={activeMapTool === 'layers'}
				aria-label={$appLocale === 'en' ? 'Map layers' : 'Camadas do mapa'}
				onclick={() => toggleMapTool('layers')}
				title={$appLocale === 'en' ? 'Map layers' : 'Camadas do mapa'}
				><RpgIcon name="layers" size={22} /></button
			><button
				class:active={activeMapTool === 'areas'}
				aria-expanded={activeMapTool === 'areas'}
				aria-label={$appLocale === 'en' ? 'Persistent areas' : 'Área persistente'}
				onclick={() => toggleMapTool('areas')}
				title={$appLocale === 'en' ? 'Persistent areas' : 'Áreas persistentes'}
				><RpgIcon name="persistent-area" size={22} /></button
			><button
				class:active={activeMapTool === 'barriers'}
				aria-expanded={activeMapTool === 'barriers'}
				aria-label={$appLocale === 'en' ? 'Barriers' : 'Barreiras'}
				onclick={() => toggleMapTool('barriers')}
				title={$appLocale === 'en' ? 'Walls and doors' : 'Paredes e portas'}
				><RpgIcon name="barrier-arch" size={22} /></button
			>{/if}<button
			class:active={pingArmed}
			data-testid="map-signal-button"
			aria-pressed={pingArmed}
			aria-label={pingArmed
				? $appLocale === 'en'
					? 'Cancel map signal'
					: 'Cancelar sinalização'
				: $appLocale === 'en'
					? 'Signal on map'
					: 'Sinalizar'}
			onclick={togglePing}
			title={pingArmed
				? $appLocale === 'en'
					? 'Click the map or cancel signal'
					: 'Clique no mapa ou cancele a sinalização'
				: $appLocale === 'en'
					? 'Signal on map'
					: 'Sinalizar'}><RpgIcon name="map-signal" size={22} /></button
		>
	</div>
	{#if toolsOpen}<section
			class="tool-popover map-tool-menu"
			aria-label={$appLocale === 'en' ? 'Ruler tool' : 'Ferramenta de régua'}
		>
			<strong>{$appLocale === 'en' ? 'Spell ruler' : 'Régua de magia'}</strong><span
				>{$appLocale === 'en' ? 'Choose an area and hold' : 'Escolha a área e segure'}
				<kbd>Shift</kbd>
				{$appLocale === 'en' ? 'while dragging on the map.' : 'enquanto arrasta no mapa.'}</span
			>
			<div class="mode-buttons">
				<button class:active={$rulerMode === 'line'} onclick={() => setRulerMode('line')}
					>{$appLocale === 'en' ? 'Line' : 'Linha'}</button
				><button class:active={$rulerMode === 'circle'} onclick={() => setRulerMode('circle')}
					>{$appLocale === 'en' ? 'Circle' : 'Círculo'}</button
				><button class:active={$rulerMode === 'cone'} onclick={() => setRulerMode('cone')}
					>{$appLocale === 'en' ? 'Cone' : 'Leque'}</button
				>
			</div>
		</section>{/if}
	{#if diceOpen}<section
			class="dice-popover map-tool-menu"
			aria-label={$appLocale === 'en' ? 'Dice tool' : 'Ferramenta de dados'}
		>
			<strong>{$appLocale === 'en' ? 'Dice' : 'Dados'}</strong>
			<label class="dice-quantity" for="quick-dice-quantity">
				{$appLocale === 'en' ? 'Quantity' : 'Quantidade'}
				<input
					id="quick-dice-quantity"
					aria-label={$appLocale === 'en' ? 'Number of dice' : 'Quantidade de dados'}
					aria-invalid={diceQuantityError ? 'true' : 'false'}
					aria-describedby="quick-dice-quantity-error"
					type="number"
					inputmode="numeric"
					min="1"
					max="100"
					step="1"
					bind:value={diceQuantity}
				/>
			</label>
			{#if diceQuantityError}<small
					id="quick-dice-quantity-error"
					class="dice-quantity-error"
					role="alert">{diceQuantityError}</small
				>{/if}
			<div class="quick-dice">
				{#each QUICK_DICE_SIDES as sides (sides)}
					<button
						disabled={Boolean(diceQuantityError) || rolling}
						aria-label={`${$appLocale === 'en' ? 'Roll' : 'Rolar'} ${diceQuantity}d${sides}`}
						onclick={() => rollQuickDie(sides)}>d{sides}</button
					>
				{/each}
			</div>
			<small
				>{$appLocale === 'en'
					? 'Use chat for expressions such as'
					: 'Use o chat para expressões como'} <code>/r 2d6+3</code>.</small
			>
		</section>{/if}
	{#if initiativeOpen}<section
			class="initiative-popover map-tool-menu"
			aria-label={$appLocale === 'en' ? 'Initiative tool' : 'Ferramenta de iniciativa'}
		>
			<header>
				<div>
					<span>{$appLocale === 'en' ? 'COMBAT' : 'COMBATE'}</span><strong
						>{$appLocale === 'en' ? 'Initiative' : 'Iniciativa'}</strong
					>
				</div>
				{#if isGM}<div class="combat-actions">
						<button onclick={() => void rollAllInitiative()} disabled={rollingInitiative}
							>{rollingInitiative
								? $appLocale === 'en'
									? 'Rolling…'
									: 'Rolando…'
								: $appLocale === 'en'
									? 'Roll all'
									: 'Rolar todos'}</button
						><button onclick={() => void nextTurn()}
							>{activeTokenId
								? $appLocale === 'en'
									? 'Next turn →'
									: 'Próximo turno →'
								: $appLocale === 'en'
									? 'Start combat'
									: 'Iniciar combate'}</button
						>{#if activeTokenId}<button class="end-combat" onclick={() => void endCombat()}
								>{$appLocale === 'en' ? 'End' : 'Encerrar'}</button
							>{/if}
					</div>{/if}
			</header>
			{#if combatants.length === 0}<p>
					{$appLocale === 'en' ? 'No tokens in this scene.' : 'Nenhum token nesta cena.'}
				</p>{:else}{#each combatants as token (token.id)}<article
						class:turn={token.persistedId === activeTokenId}
						class:movement-selected={token.persistedId === selectedTokenId}
					>
						<i style={`background:#${token.cor.toString(16).padStart(6, '0')}`}></i>
						{#if token.persistedId && (isGM || token.isOwned)}<button
								class="movement-select"
								class:selected={token.persistedId === selectedTokenId}
								aria-pressed={token.persistedId === selectedTokenId}
								aria-label={$appLocale === 'en'
									? `Select ${token.nome} to move`
									: `Selecionar ${token.nome} para movimentar`}
								title={$appLocale === 'en' ? 'Select to move' : 'Selecionar para movimentar'}
								onclick={() => selectForMovement(token.persistedId!)}>{token.nome}</button
							>{:else}<strong>{token.nome}</strong>{/if}
						{#if isGM}<button class="turn-select" onclick={() => void selectTurn(token.persistedId)}
								>{token.persistedId === activeTokenId ? 'Ativo' : 'Ativar'}</button
							><input
								type="number"
								value={token.iniciativa}
								onchange={(event) =>
									void setInitiative(token.id, token.persistedId, event.currentTarget.value)}
							/>{:else}{#if token.isOwned}<button
									class="turn-select"
									onclick={() => void rollOwnInitiative(token)}
									disabled={rollingInitiative}>Rolar</button
								>{/if}<span>{token.iniciativa}</span>{/if}
					</article>{/each}{/if}
		</section>{/if}
</div>

<style>
	.table-tools {
		position: absolute;
		z-index: 16;
		top: 0.8rem;
		left: 0.9rem;
	}
	.tool-group {
		display: grid;
		gap: 0.4rem;
	}
	.tool-group button {
		display: grid;
		place-items: center;
		width: 2.35rem;
		height: 2.35rem;
		border: 1px solid rgba(216, 173, 103, 0.45);
		border-radius: 8px;
		color: #f0cb85;
		background: rgba(30, 23, 27, 0.92);
		box-shadow: 0 5px 15px rgba(0, 0, 0, 0.35);
		cursor: pointer;
		font-size: 1.1rem;
	}
	.tool-group button:hover,
	.tool-group button.active {
		background: #493020;
		border-color: #e0b86f;
	}
	.tool-popover,
	.dice-popover,
	.initiative-popover {
		position: absolute;
		top: 0;
		left: 2.85rem;
		width: 300px;
	}
	.tool-popover {
		gap: 0.55rem;
	}
	.dice-popover {
		top: 5.5rem;
		gap: 0.55rem;
	}
	.dice-popover strong {
		font-weight: 700;
	}
	.dice-quantity {
		display: grid;
		grid-template-columns: 1fr 5.5rem;
		align-items: center;
		gap: 0.6rem;
		color: #e8d2aa;
		font-size: 0.75rem;
	}
	.dice-quantity input {
		min-width: 0;
	}
	.dice-quantity input[aria-invalid='true'] {
		border-color: #d47468;
	}
	.dice-popover .dice-quantity-error {
		color: #ffb2aa;
	}
	.dice-popover small {
		color: #bcae9f;
		font-size: 0.7rem;
	}
	.mode-buttons {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 0.35rem;
	}
	.mode-buttons button {
		font-size: 0.7rem;
	}
	.tool-popover strong,
	.initiative-popover strong {
		font-weight: 700;
	}
	.tool-popover span,
	.initiative-popover p {
		color: #bcae9f;
		font-size: 0.75rem;
		line-height: 1.45;
	}
	kbd {
		border: 1px solid #665042;
		border-radius: 4px;
		padding: 0.08rem 0.26rem;
		color: #f4dfb6;
		background: #171216;
	}
	.quick-dice {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 0.35rem;
		margin-top: 0.2rem;
	}
	.quick-dice button,
	.initiative-popover header button {
		font-weight: 700;
		font-size: 0.72rem;
	}
	.quick-dice button:disabled {
		cursor: not-allowed;
		opacity: 0.48;
	}
	.initiative-popover {
		max-height: min(62vh, 520px);
		overflow: auto;
	}
	.initiative-popover header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 0.65rem;
	}
	.initiative-popover header div {
		display: grid;
		gap: 0.15rem;
	}
	.combat-actions {
		display: flex;
		gap: 0.35rem;
	}
	.initiative-popover header .end-combat {
		border-color: #69413d;
		color: #e7b3aa;
		background: #2a1b1c;
	}
	.initiative-popover header span {
		color: #b58b52;
		font-size: 0.58rem;
		font-weight: 800;
		letter-spacing: 0.1em;
	}
	.initiative-popover article {
		display: flex;
		align-items: center;
		gap: 0.45rem;
		padding: 0.48rem;
		border-top: 1px solid rgba(216, 173, 103, 0.12);
		font-size: 0.78rem;
	}
	.initiative-popover article.turn {
		border-left: 2px solid #e0b86f;
		background: rgba(115, 71, 34, 0.25);
	}
	.initiative-popover article.movement-selected {
		outline: 1px solid rgba(110, 190, 210, 0.65);
		outline-offset: -1px;
	}
	.movement-select {
		flex: 1;
		min-width: 0;
		overflow: hidden;
		padding: 0.1rem 0.15rem;
		border: 1px solid transparent;
		border-radius: 4px;
		color: #e8ddd0;
		background: transparent;
		font:
			600 0.84rem Georgia,
			serif;
		text-align: left;
		text-overflow: ellipsis;
		white-space: nowrap;
		cursor: pointer;
	}
	.movement-select:hover,
	.movement-select.selected {
		border-color: #6ebed2;
		color: #c9f4ff;
		background: rgba(48, 112, 126, 0.25);
	}
	.movement-select:focus-visible {
		outline: 2px solid #c9f4ff;
		outline-offset: 2px;
	}
	.turn-select {
		border: 1px solid #765d3d;
		border-radius: 5px;
		padding: 0.25rem 0.35rem;
		color: #f0d29d;
		background: #2b211c;
		font-size: 0.62rem;
		cursor: pointer;
	}
	.initiative-popover i {
		width: 0.55rem;
		height: 0.55rem;
		border-radius: 50%;
	}
	.initiative-popover article strong {
		flex: 1;
		overflow: hidden;
		color: #e8ddd0;
		font:
			600 0.84rem Georgia,
			serif;
		text-overflow: ellipsis;
		white-space: nowrap;
	}
	.initiative-popover input {
		width: 3rem;
		border: 1px solid #5c493b;
		border-radius: 5px;
		padding: 0.25rem;
		color: #f0cb85;
		background: #171216;
		text-align: center;
	}
	.initiative-popover article > span {
		color: #f0cb85;
		font-weight: 800;
	}
	@media (max-width: 760px) {
		.table-tools {
			top: 0.75rem;
			left: 50%;
			bottom: auto;
			transform: translateX(-50%);
		}
		.tool-group {
			display: flex;
		}
		.tool-group button {
			width: 3rem;
			height: 3rem;
			font-size: 1.25rem;
		}
		.tool-popover,
		.dice-popover,
		.initiative-popover {
			top: 3.55rem;
			bottom: auto;
			left: 50%;
			width: min(340px, calc(100vw - 1.5rem));
			transform: translateX(-50%);
		}
	}
</style>
