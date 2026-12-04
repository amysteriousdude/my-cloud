<!-- hello there, tf u doing on my code???? -->
<!-- src/routes/+page.svelte -->
<script lang="ts">
  import { onMount } from 'svelte';
  import Login from '$lib/components/Login.svelte';
  import Sidebar from '$lib/components/Sidebar.svelte';
  import Dock from '$lib/components/Dock.svelte';
  import Files from '$lib/tabs/Files.svelte';
  import Generators from '$lib/tabs/Generators.svelte';
  import Downloader from '$lib/tabs/Downloader.svelte';
  import CraftPane from '$lib/craft/CraftPane.svelte';
  import Editor     from '$lib/tabs/Editor.svelte';
  import BookEditor from '$lib/tabs/BookEditor.svelte';
  import Stats      from '$lib/tabs/Stats.svelte';
  import Vault	    from '$lib/tabs/Vault.svelte';
  import Notes      from '$lib/tabs/Notes.svelte';
  import Console    from '$lib/tabs/Console.svelte';
  import Dictionary from '$lib/tabs/Dictionary.svelte';
  import Search     from '$lib/tabs/Search.svelte';
  import Translator from '$lib/tabs/Translator.svelte';
  import ApiTester  from '$lib/tabs/ApiTester.svelte';
  import Database   from '$lib/tabs/Database.svelte';
  import AiChat     from '$lib/tabs/AiChat.svelte';
  import FXLazy     from '$lib/tabs/FXLazy.svelte';
  import Utilities  from '$lib/tabs/Utilities.svelte';
  import BottomBar  from '$lib/components/BottomBar.svelte';
  import Toast      from '$lib/components/Toast.svelte';
  import { branding, loadBranding } from '$lib/branding.svelte';

  let { data } = $props();
  let user = $derived(data.user);
  let apiKey = $derived(data.apiKey);
  let encryptedApiKey = $derived(data.encryptedApiKey);

  type Tab = 'files' | 'generators' | 'downloader' | 'draw' | 'pdf' | 'film' | 'vector' | 'light' | 'effect' | 'design' | 'word' | 'deck' | 'grid' | 'sound' | 'stats' | 'editor' | 'vault' | 'notes' | 'console' | 'dictionary' | 'search' | 'translator' | 'apitester' | 'database' | 'ai' | 'fx' | 'utility' | 'book';
  let activeTab = $state<Tab>('files');
  let editorFile = $state<{ metaFileId: string; fileName: string } | null>(null);
  let filesRefreshNonce = $state(0);

  type BarButton = { icon: any; label: string; onClick: () => void; primary?: boolean; danger?: boolean; disabled?: boolean };
  type BarConfig = { input?: { placeholder: string; value: string; oninput: (v: string) => void; onsubmit: () => void; shortcutHint?: string; loading?: boolean }; buttons?: BarButton[] } | null;
  let barConfig = $state<BarConfig>(null);

  function bumpRefreshNonce() {
    filesRefreshNonce += 1;
  }

  let fileCount    = $state(0);
  let folderCount  = $state(0);
  let storageBytes = $state(0);

  let theme = $state<'system' | 'light' | 'dark'>('system');

  const THEME_VARS: Record<string, Record<string, string>> = {
    dark: {
      '--bg-1':'#080808','--bg-2':'#101010','--bg-3':'#141414',
      '--text-1':'#e2e2e2','--text-2':'#888','--text-3':'#444',
      '--border':'#1a1a1a','--border-hover':'#333',
      '--accent':'#6366f1','--hover':'rgba(255,255,255,.04)',
      '--green':'#4ade80','--green-border':'#2a3d2e',
      '--red':'#f87171','--red-border':'#3d1515','--red-bg':'#1f0a0a'
    },
    light: {
      '--bg-1':'#fafafa','--bg-2':'#ffffff','--bg-3':'#f0f0f0',
      '--text-1':'#1a1a1a','--text-2':'#555','--text-3':'#999',
      '--border':'#e0e0e0','--border-hover':'#bbb',
      '--accent':'#4f46e5','--hover':'rgba(0,0,0,.04)',
      '--green':'#16a34a','--green-border':'#bbf7d0',
      '--red':'#dc2626','--red-border':'#fca5a5','--red-bg':'#fef2f2'
    }
  };

  function applyTheme() {
    if (typeof document === 'undefined') return;
    const isDark = theme === 'dark' || (theme === 'system' && !window.matchMedia('(prefers-color-scheme: light)').matches);
    const vars = isDark ? THEME_VARS.dark : THEME_VARS.light;
    const el = document.documentElement;
    el.setAttribute('data-theme', isDark ? 'dark' : 'light');
    for (const [k, v] of Object.entries(vars)) el.style.setProperty(k, v);
  }

  function cycleTheme() {
    theme = theme === 'system' ? 'light' : theme === 'light' ? 'dark' : 'system';
    localStorage.setItem('theme', theme);
    applyTheme();
  }

  onMount(() => {
    loadBranding();

    const saved = localStorage.getItem('theme');
    if (saved === 'light' || saved === 'dark' || saved === 'system') theme = saved as any;
    applyTheme();

    const onVisible = () => {
      if (document.visibilityState === 'visible') bumpRefreshNonce();
    };
    const onFocus = () => bumpRefreshNonce();

    document.addEventListener('visibilitychange', onVisible);
    window.addEventListener('focus', onFocus);

    const refreshTimer = window.setInterval(() => {
      if (activeTab === 'files') bumpRefreshNonce();
    }, 30_000);

    return () => {
      document.removeEventListener('visibilitychange', onVisible);
      window.removeEventListener('focus', onFocus);
      window.clearInterval(refreshTimer);
    };
  });

  $effect(() => { const _ = theme; applyTheme(); });

  async function logout() {
    await fetch('/api/auth/logout', { method: 'POST' });
    window.location.reload();
  }

  function onLoginSuccess() {
    window.location.reload();
  }

  let dockMode = $state<'dock' | 'sidebar'>('dock');
  let dockPosition = $state('bottom');

  let dockHovered = $state(false);
  let dockHoverTimeout: ReturnType<typeof setTimeout> | null = null;
  let isCraftTab = $derived(['draw', 'pdf', 'film', 'vector', 'light', 'effect', 'design', 'word', 'deck', 'grid', 'sound'].includes(activeTab));
  let mcImmersive = $state(false);
  let isImmersive = $derived(isCraftTab || (activeTab === 'utility' && mcImmersive));
  let dockAutoHide = $derived(isImmersive && dockMode === 'dock');

  function onDockHoverZoneEnter() {
    if (dockHoverTimeout) { clearTimeout(dockHoverTimeout); dockHoverTimeout = null; }
    dockHovered = true;
  }

  function onDockHoverZoneLeave() {
    dockHoverTimeout = setTimeout(() => { dockHovered = false; }, 300);
  }

  function onBarEnter() {
    if (dockHoverTimeout) { clearTimeout(dockHoverTimeout); dockHoverTimeout = null; }
  }

  function loadDockMode() {
    try {
      const mode = localStorage.getItem('dock-mode');
      if (mode === 'sidebar' || mode === 'dock') dockMode = mode;
      const pos = localStorage.getItem('dock-position');
      if (pos) dockPosition = pos;
    } catch {}
  }

  $effect(() => { loadDockMode(); });
</script>

<svelte:head>
  <title>{branding.name}'s Cloud</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600&family=Geist+Mono:wght@400;500&display=swap" rel="stylesheet" />
</svelte:head>

{#if !user}
  <Login onsuccess={onLoginSuccess} />

{:else}
  <div class="app" class:dock-mode={dockMode === 'dock'} class:dock-left={dockMode === 'dock' && dockPosition === 'left'} class:dock-right={dockMode === 'dock' && dockPosition === 'right'}>
    {#if dockMode === 'sidebar'}
      <Sidebar
        {user}
        {theme}
        {fileCount}
        {folderCount}
        {storageBytes}
        {activeTab}
        oncycleTheme={cycleTheme}
        onlogout={logout}
        ontabchange={(t) => activeTab = t}
      />
    {:else}
      <BottomBar
        {user}
        {theme}
        {fileCount}
        {folderCount}
        {storageBytes}
        {activeTab}
        autoHide={dockAutoHide}
        bind:dockHovered
        config={barConfig}
        onbarenter={onBarEnter}
        oncycleTheme={cycleTheme}
        onlogout={logout}
        ontabchange={(t: Tab) => { activeTab = t; barConfig = null; }}
      />
    {/if}

    <main class="main" class:draw-fullscreen={dockAutoHide && !dockHovered} class:craft-mode={isImmersive} class:ai-active={activeTab === 'ai'}>
      {#if activeTab === 'files'}
        <Files
          {user}
          {apiKey}
          {encryptedApiKey}
          {theme}
          refreshNonce={filesRefreshNonce}
          onfileCountChange={(n) => fileCount = n}
          onfolderCountChange={(n) => folderCount = n}
          onstorageChange={(b) => storageBytes = b}
          oneditimage={(f) => { editorFile = f; activeTab = 'editor'; }}
        />
      {:else if activeTab === 'generators'}
        <Generators />
      {:else if activeTab === 'downloader'}
        <Downloader />
      {:else if activeTab === 'stats'}
        <Stats {apiKey} />
      {:else if activeTab === 'editor'}
        <Editor {apiKey} initialFile={editorFile} />
      {:else if activeTab === 'vault'}
      	<Vault />
      {:else if activeTab === 'notes'}
        <Notes {apiKey} />
      {:else if activeTab === 'console'}
        <Console {apiKey} />
      {:else if activeTab === 'dictionary'}
        <Dictionary />
      {:else if activeTab === 'search'}
        <Search bind:barConfig />
      {:else if activeTab === 'translator'}
        <Translator />
      {:else if activeTab === 'apitester'}
        <ApiTester />
      {:else if activeTab === 'database'}
        <Database {apiKey} />
      {:else if activeTab === 'fx'}
        <FXLazy {apiKey} active />
      {:else if activeTab === 'utility'}
        <Utilities {user} {apiKey} onimmersive={(on) => (mcImmersive = on)} />
      {:else if activeTab === 'book'}
        <BookEditor {apiKey} />
      {/if}

      <div class="craft-host" class:craft-show={activeTab === 'draw'}>
        <CraftPane
          label="PhotoCraft"
          jsPath="/photocraft/photocraft-web-d1c0874c5553435c.js"
          wasmPath="/photocraft/photocraft-web-d1c0874c5553435c_bg.wasm"
          canvasId="photocraft_canvas"
          active={activeTab === 'draw'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'pdf'}>
        <CraftPane
          label="PdfCraft"
          jsPath="/pdfcraft/pdfcraft-web-a5e9b1d863d1ae9b.js"
          wasmPath="/pdfcraft/pdfcraft-web-a5e9b1d863d1ae9b_bg.wasm.gz"
          canvasId="pdfcraft"
          active={activeTab === 'pdf'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'film'}>
        <CraftPane
          label="FilmCraft"
          jsPath="/filmcraft/filmcraft_web.js"
          wasmPath="/filmcraft/filmcraft_web_bg.wasm.gz"
          canvasId="filmcraft_canvas"
          active={activeTab === 'film'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'vector'}>
        <CraftPane
          label="VectorCraft"
          jsPath="/vectorcraft/vectorcraft-web-dc0d7ab8eeca049b.js"
          wasmPath="/vectorcraft/vectorcraft-web-dc0d7ab8eeca049b_bg.wasm.gz"
          canvasId="vectorcraft_canvas"
          active={activeTab === 'vector'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'light'}>
        <CraftPane
          label="LightCraft"
          jsPath="/lightcraft/lightcraft_web.js"
          wasmPath="/lightcraft/lightcraft_web_bg.wasm.gz"
          canvasId="lightcraft_canvas"
          moduleGlobal="lightcraftModule"
          active={activeTab === 'light'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'effect'}>
        <CraftPane
          label="EffectCraft"
          jsPath="/effectcraft/effectcraft_web.js"
          wasmPath="/effectcraft/effectcraft_web_bg.wasm.gz"
          canvasId="effectcraft_canvas"
          moduleGlobal="effectcraftModule"
          active={activeTab === 'effect'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'design'}>
        <CraftPane
          label="DesignCraft"
          jsPath="/designcraft/designcraft-web-47bda5c2b7b43c6c.js"
          wasmPath="/designcraft/designcraft-web-47bda5c2b7b43c6c_bg.wasm.gz"
          canvasId="designcraft_canvas"
          active={activeTab === 'design'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'word'}>
        <CraftPane
          label="WordCraft"
          jsPath="/wordcraft/wordcraft-web-bf24e657ac946abf.js"
          wasmPath="/wordcraft/wordcraft-web-bf24e657ac946abf_bg.wasm.gz"
          canvasId="wordcraft_canvas"
          active={activeTab === 'word'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'deck'}>
        <CraftPane
          label="DeckCraft"
          jsPath="/deckcraft/deckcraft-web-1c141558cb0a5c2c.js"
          wasmPath="/deckcraft/deckcraft-web-1c141558cb0a5c2c_bg.wasm.gz"
          canvasId="deckcraft_canvas"
          active={activeTab === 'deck'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'grid'}>
        <CraftPane
          label="GridCraft"
          jsPath="/gridcraft/gridcraft-web-9ff3b9315f5260cf.js"
          wasmPath="/gridcraft/gridcraft-web-9ff3b9315f5260cf_bg.wasm"
          canvasId="gridcraft_canvas"
          active={activeTab === 'grid'}
        />
      </div>
      <div class="craft-host" class:craft-show={activeTab === 'sound'}>
        <CraftPane
          label="SoundCraft"
          jsPath="/soundcraft/soundcraft-web-b3884c402b3ea57e.js"
          wasmPath="/soundcraft/soundcraft-web-b3884c402b3ea57e_bg.wasm"
          canvasId="soundcraft_canvas"
          active={activeTab === 'sound'}
        />
      </div>
    </main>

    <!-- AI floating panel (rendered outside main, above Bottom Bar) -->
    {#if activeTab === 'ai'}
      <AiChat {apiKey} bind:barConfig />
    {/if}
  </div>
{/if}

<Toast />

{#if dockAutoHide}
  <!-- svelte-ignore a11y_no_static_element_interactions -->
  <div
    class="dock-hover-zone"
    onmouseenter={onDockHoverZoneEnter}
    onmouseleave={onDockHoverZoneLeave}
  ></div>
{/if}

<style>
  .app { display: flex; flex-direction: row; min-height: 100vh; }
  .main {
    flex: 1;
    min-width: 0;
    transition: margin 0.22s cubic-bezier(.16,1,.3,1);
  }

  .craft-host { display: none; height: 100%; width: 100%; overflow: hidden; }
  .craft-host.craft-show { display: block; }

  .main.craft-mode {
    height: 100vh;
    overflow: hidden;
  }

  /* Sidebar mode: left margin */
  .app:not(.dock-mode) .main {
    margin-left: var(--sb-width, 52px);
  }

  /* Dock left/right: side margin */
  .app.dock-left .main { margin-left: 80px; margin-right: 0; }
  .app.dock-right .main { margin-left: 0; margin-right: 80px; }

  /* Dock bottom/top: no side margin, bottom padding for the dock bar */
  .app.dock-mode:not(.dock-left):not(.dock-right) .main { margin-left: 0; margin-right: 0; padding-bottom: 80px; }

  .main.draw-fullscreen {
    padding-bottom: 0 !important;
  }

  .main.ai-active {
    opacity: .3;
    filter: blur(2px);
    pointer-events: none;
    transition: all .3s cubic-bezier(.16,1,.3,1);
  }

  @media (max-width: 600px) {
    .main { margin-left: 0 !important; margin-right: 0 !important; padding-bottom: 80px; }
  }

  .fx-lazy-loading {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
    gap: 12px;
    color: var(--text-3);
  }
  .fx-lazy-spinner {
    width: 28px;
    height: 28px;
    border: 2px solid var(--border);
    border-top-color: var(--accent);
    border-radius: 50%;
    animation: fx-spin 0.8s linear infinite;
  }
  @keyframes fx-spin {
    to { transform: rotate(360deg); }
  }
  .fx-lazy-error {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
    gap: 10px;
    color: var(--text-2);
    text-align: center;
    padding: 20px;
  }
  .fx-lazy-error button {
    background: var(--accent);
    color: white;
    border: none;
    border-radius: 6px;
    padding: 8px 16px;
    cursor: pointer;
    font-family: inherit;
  }
</style>
