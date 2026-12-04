<!-- hello there, tf u doing on my code???? -->
<script lang="ts">
  import { IconSearch, IconPhoto, IconVideo, IconNews, IconLetterX, IconLoader2, IconGlobe, IconBolt, IconLayoutList, IconSettings, IconArrowLeft, IconCheck } from '@tabler/icons-svelte';

  let { barConfig = $bindable(null) }: { barConfig?: any } = $props();

  type Provider = { id: string; label: string; icon: any; color: string };
  const PROVIDERS: Provider[] = [
    { id: 'google',   label: 'Google',   icon: IconGlobe,   color: '#4285f4' },
    { id: 'bing',     label: 'Bing',     icon: IconBolt,     color: '#00a4ef' },
    { id: 'duckduckgo', label: 'DuckDuckGo', icon: IconLayoutList, color: '#de5833' },
  ];

  type Mode = 'web' | 'image' | 'video' | 'news';
  const MODES: { id: Mode; label: string; icon: any; color: string }[] = [
    { id: 'web',   label: 'Web',   icon: IconGlobe,   color: '#4285f4' },
    { id: 'image', label: 'Images', icon: IconPhoto, color: '#de5833' },
    { id: 'video', label: 'Video',  icon: IconVideo, color: '#ef4444' },
    { id: 'news',  label: 'News',   icon: IconNews,  color: '#10b981' },
  ];

  let query = $state('');
  let provider = $state<Provider>(PROVIDERS[0]);
  let mode = $state<Mode>('web');
  let results: any[] = $state([]);
  let related: string[] = $state([]);
  let loading = $state(false);
  let error = $state<string | null>(null);
  let npt = $state<string | null>(null);
  let page = $state(0);
  let searchTime = $state<number | null>(null);
  let showSettings = $state(false);

  function fetchTimeout(url: string, ms = 15000) {
    const c = new AbortController();
    const t = setTimeout(() => c.abort(), ms);
    return fetch(url, { signal: c.signal }).finally(() => clearTimeout(t));
  }

  async function doSearch(q: string, prov: Provider, m: Mode) {
    if (!q.trim()) return;
    loading = true; error = null; results = []; related = []; npt = null;
    const start = performance.now();
    try {
      const url = `https://search.yonderly.org/api/v1/${m}?s=${encodeURIComponent(q)}&scraper=${prov.id}`;
      const r = await fetchTimeout(url);
      if (!r.ok) throw new Error(`HTTP ${r.status}`);
      const d = await r.json();
      npt = d.npt ?? null;
      if (m === 'web') results = (d.web ?? []).map((item: any) => ({ ...item, provider: prov.id }));
      else if (m === 'image') results = (d.image ?? []).map((item: any) => ({ ...item, provider: prov.id }));
      else if (m === 'video') results = (d.video ?? []).map((item: any) => ({ ...item, provider: prov.id }));
      else if (m === 'news') results = (d.news ?? []).map((item: any) => ({ ...item, provider: prov.id }));
      related = (d.related ?? []).slice(0, 8);
      searchTime = performance.now() - start;
    } catch (e: any) {
      error = e?.message ?? 'Search failed';
    } finally {
      loading = false;
    }
  }

  function runSearch() { page = 0; doSearch(query.trim(), provider, mode); }
  function changeProv(p: Provider) { provider = p; page = 0; runSearch(); closeSettings(); }
  function changeMode(m: Mode) { mode = m; page = 0; runSearch(); closeSettings(); }
  function nextPage() { page += 1; runSearch(); }
  function prevPage() { if (page > 0) { page -= 1; runSearch(); } }
  function openSettings() { showSettings = true; }
  function closeSettings() { showSettings = false; }
  function clearQuery() { query = ''; results = []; error = null; npt = null; searchTime = null; updateBarConfig(); }

  // No auto-search on every keystroke — search only runs on Enter / Search button
  // / deliberate provider or mode change above.

  function updateBarConfig() {
    const providers = PROVIDERS.map(p => ({
      id: p.id,
      label: p.label,
      color: p.color,
      active: provider.id === p.id,
      onClick: () => changeProv(p),
    }));

    const chatActions = [
      { icon: IconSettings, label: 'Settings', onClick: openSettings },
    ];

    barConfig = {
      aiChat: { providers, chatActions },
      input: {
        placeholder: `Search with ${provider.label}…`,
        value: query,
        oninput: (v: string) => { query = v; },
        onsubmit: runSearch,
        loading,
      },
      buttons: [
        { icon: IconSearch, label: 'Search', onClick: runSearch, primary: true, disabled: loading || !query.trim() },
      ],
    };
  }

  $effect(() => {
    const _ = provider;
    const __ = mode;
    const ___ = loading;
    updateBarConfig();
  });
</script>

<div class="search-root">
  <div class="search-header">
    <div class="search-title"><IconSearch size={20} stroke={1.8} /><span>Search</span></div>
    <p class="search-sub">Web search powered by Yonderly · Pick your engine in Settings</p>
  </div>

  <div class="search-results">
    {#if loading}
      <div class="search-loading"><IconLoader2 size={28} stroke={1.5} class="spin" /><span>Searching…</span></div>
    {:else if error}
      <div class="search-empty"><IconLetterX size={44} stroke={1} /><span class="search-empty-title">{error}</span><button class="search-retry" onclick={runSearch}>Try again</button></div>
    {:else if results.length === 0}
      <div class="search-empty"><IconGlobe size={44} stroke={1} /><span class="search-empty-title">No results</span><p class="search-empty-sub">Try another query or switch engine.</p></div>
    {:else}
      <div class="search-stats">
        <span>{results.length} results</span>
        {#if npt}<span class="search-npt">npt: {npt}</span>{/if}
        {#if searchTime !== null}<span class="search-time">{searchTime.toFixed(0)} ms</span>{/if}
        <span class="search-sep">·</span><button class="search-page" disabled={page === 0} onclick={prevPage}>← Prev</button>
        <button class="search-page" onclick={nextPage}>Next →</button>
      </div>

      {#if mode === 'image'}
        <div class="search-grid">
          {#each results as item}
            <div class="search-card search-card-img">
              {#if item.source?.[0]?.url}
                <a href={item.url} target="_blank" rel="noopener" class="search-img-wrap">
                  <img src={item.source[0].url} alt={item.title} loading="lazy" />
                </a>
              {/if}
              <div class="search-card-body">
                <div class="search-card-title"><a href={item.url} target="_blank" rel="noopener">{item.title}</a></div>
                <div class="search-card-meta">{item.source?.map((s: any) => s.url).join(', ') || item.url}</div>
              </div>
            </div>
          {/each}
        </div>
      {:else}
        <div class="search-list">
          {#each results as item}
            <div class="search-card">
              <div class="search-card-head">
                <div class="search-card-title"><a href={item.url} target="_blank" rel="noopener">{item.title}</a></div>
                <span class="search-prov-badge" style="--c:{provider.color}">{provider.id}</span>
              </div>
              {#if item.description}<div class="search-card-desc">{@html item.description}</div>{/if}
              <div class="search-card-foot">
                <span class="search-card-url">{item.url.replace(/^https?:\/\//, '')}</span>
                {#if item.date}<span class="search-card-date">{item.date}</span>{/if}
              </div>
            </div>
          {/each}
        </div>
      {/if}

      {#if related.length > 0}
        <div class="search-related">
          <span class="search-related-label">Related:</span>
          {#each related as rel}
            <button class="search-related-chip" onclick={() => { query = rel; runSearch(); }}>{rel}</button>
          {/each}
        </div>
      {/if}
    {/if}
  </div>

  <!-- Settings overlay -->
  {#if showSettings}
    <div class="search-settings-backdrop" onclick={closeSettings} onmousedown={(e) => e.stopPropagation()}>
      <div class="search-settings-panel" onmousedown={(e) => e.stopPropagation()}>
        <div class="search-settings-head">
          <button class="search-settings-back" onclick={closeSettings}><IconArrowLeft size={18} stroke={1.8} /></button>
          <div class="search-settings-title">Search Settings</div>
          <button class="search-settings-done" onclick={closeSettings}><IconCheck size={18} stroke={1.8} /></button>
        </div>

        <div class="search-settings-section">
          <div class="search-settings-section-title">Engine</div>
          <div class="search-settings-grid">
            {#each PROVIDERS as p}
              <button class="search-settings-item" class:active={provider.id === p.id} style={p.color ? `--c:${p.color}` : ''} onclick={() => changeProv(p)}>
                <div class="search-settings-item-icon"><p.icon size={20} stroke={1.8} /></div>
                <div>
                  <div class="search-settings-item-name">{p.label}</div>
                  <div class="search-settings-item-desc">search.yonderly.org · {p.id}</div>
                </div>
                {#if provider.id === p.id}<IconCheck size={16} stroke={2} class="search-settings-check" />{/if}
              </button>
            {/each}
          </div>
        </div>

        <div class="search-settings-section">
          <div class="search-settings-section-title">Mode</div>
          <div class="search-settings-grid">
            {#each MODES as m}
              <button class="search-settings-item" class:active={mode === m.id} style={m.color ? `--c:${m.color}` : ''} onclick={() => changeMode(m.id as Mode)}>
                <div class="search-settings-item-icon"><m.icon size={20} stroke={1.8} /></div>
                <div>
                  <div class="search-settings-item-name">{m.label}</div>
                  <div class="search-settings-item-desc">{m.id} results</div>
                </div>
                {#if mode === m.id}<IconCheck size={16} stroke={2} class="search-settings-check" />{/if}
              </button>
            {/each}
          </div>
        </div>

        <div class="search-settings-footer">
          <p class="search-settings-footer-text">Results come from <b>search.yonderly.org</b>. Switch engines to compare.</p>
        </div>
      </div>
    </div>
  {/if}
</div>

<style>
  :root {
    --search-radius: 14px;
  }

  .search-root { padding: 24px 32px; max-width: 1000px; margin: 0 auto; height: 100%; display: flex; flex-direction: column; }

  .search-header { margin-bottom: 2px; }
  .search-title { display: flex; align-items: center; gap: 10px; font-size: 24px; font-weight: 800; color: var(--text-1); letter-spacing: -0.5px; }
  :global(.dark) .search-title, .search-title { color: var(--text-1); }
  .search-sub { color: var(--text-3); font-size: 13px; margin-top: 4px; }

  .search-results { flex: 1; overflow-y: auto; display: flex; flex-direction: column; gap: 12px; padding-bottom: 40px; }
  .search-loading, .search-empty { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 14px; padding: 90px 0; color: var(--text-3); font-size: 14px; text-align: center; }
  .search-empty-title { font-size: 15px; font-weight: 700; color: var(--text-1); margin: 0; }
  .search-empty-sub { font-size: 12.5px; color: var(--text-3); margin-top: 4px; }
  .search-retry { margin-top: 12px; background: var(--accent); color: #fff; border: none; border-radius: 8px; padding: 7px 16px; font-size: 12.5px; font-weight: 600; cursor: pointer; font-family: inherit; }
  .search-retry:hover { opacity: .9; }

  :global(.spin) { animation: spin 1s linear infinite; }
  @keyframes spin { from { transform: rotate(0) } to { transform: rotate(360) } }

  .search-stats { display: flex; align-items: center; gap: 10px; font-size: 12px; color: var(--text-3); font-family: 'Geist Mono', monospace; margin-bottom: 4px; flex-wrap: wrap; }
  .search-npt { color: var(--text-2); }
  .search-time { color: var(--accent); }
  .search-sep { opacity: .5; }
  .search-page { background: var(--bg-2); border: 1px solid var(--border); color: var(--text-1); padding: 3px 11px; border-radius: 8px; font-size: 11.5px; cursor: pointer; font-family: inherit; }
  .search-page:hover { border-color: var(--accent); }
  .search-page:disabled { opacity: .4; cursor: not-allowed; }

  .search-list { display: flex; flex-direction: column; gap: 8px; }
  .search-card { background: var(--bg-3); border: 1px solid var(--border); border-radius: var(--search-radius); padding: 14px 16px; transition: border-color .15s, transform .1s; cursor: pointer; }
  .search-card:hover { border-color: var(--border-hover); transform: translateY(-1px); }
  .search-card-head { display: flex; align-items: flex-start; gap: 10px; margin-bottom: 6px; }
  .search-card-title { font-size: 15.5px; font-weight: 700; color: var(--text-1); margin: 0; line-height: 1.35; flex: 1; }
  .search-card-title a { color: var(--text-1); text-decoration: none; }
  .search-card-title a:hover { text-decoration: underline; color: var(--accent); }
  .search-prov-badge { display: inline-block; font-size: 8.5px; font-weight: 800; letter-spacing: .3px; color: var(--c, var(--accent)); border: 1px solid color-mix(in srgb, var(--c, var(--accent)) 35%, transparent); background: color-mix(in srgb, var(--c, var(--accent)) 9%, transparent); padding: 1.5px 7px; border-radius: 6px; flex-shrink: 0; margin-top: 3px; text-transform: uppercase; }
  .search-card-desc { font-size: 13px; color: var(--text-2); line-height: 1.5; margin: 0 0 8px 0; }
  .search-card-foot { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
  .search-card-url { font-size: 11.5px; color: var(--text-3); font-family: 'Geist Mono', monospace; flex: 1; }
  .search-card-date { font-size: 10.5px; color: var(--text-3); font-style: italic; }

  .search-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(190px, 1fr)); gap: 14px; }
  .search-card-img { background: var(--bg-2); border: 1px solid var(--border); border-radius: var(--search-radius); overflow: hidden; display: flex; flex-direction: column; height: 230px; cursor: pointer; transition: border-color .15s; }
  .search-card-img:hover { border-color: var(--accent); }
  .search-img-wrap { position: relative; width: 100%; height: 150px; overflow: hidden; background: var(--bg-3); display: flex; align-items: center; justify-content: center; }
  .search-img-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform .3s ease; }
  .search-card-img:hover .search-img-wrap img { transform: scale(1.03); }
  .search-card-img .search-card-body { padding: 10px 12px; flex: 1; display: flex; flex-direction: column; }
  .search-card-img .search-card-title { font-size: 13px; font-weight: 700; color: var(--text-1); line-height: 1.4; margin-bottom: 4px; }
  .search-card-img .search-card-title a { color: var(--text-1); }
  .search-card-img .search-card-meta { font-size: 10.5px; color: var(--text-3); font-family: 'Geist Mono', monospace; line-height: 1.4; }

  .search-related { margin-top: 2px; }
  .search-related-label { font-size: 11px; font-weight: 800; color: var(--text-3); text-transform: uppercase; letter-spacing: .5px; margin-bottom: 8px; display: block; }
  .search-related-chip { display: inline-block; padding: 4px 11px; border-radius: 999px; border: 1px solid var(--border); background: var(--bg-3); color: var(--text-2); font-size: 11.5px; cursor: pointer; transition: .13s; margin-right: 6px; margin-bottom: 6px; }
  .search-related-chip:hover { border-color: var(--accent); color: var(--accent); }

  /* ── Settings overlay ── */
  .search-settings-backdrop { position: fixed; inset: 0; z-index: 600; background: rgba(0,0,0,.35); backdrop-filter: blur(6px); display: flex; align-items: center; justify-content: center; padding: 24px; }
  .search-settings-panel { background: var(--bg-2); border: 1px solid var(--border); border-radius: 18px; width: 420px; max-width: 92vw; max-height: 82vh; overflow-y: auto; box-shadow: 0 24px 80px rgba(0,0,0,.45); animation: settingsIn .18s ease-out; }
  @keyframes settingsIn { from { opacity: 0; transform: translateY(12px) scale(.98); } to { opacity: 1; transform: translateY(0) scale(1); } }
  .search-settings-head { display: flex; align-items: center; justify-content: space-between; padding: 16px 18px 12px; border-bottom: 1px solid color-mix(in srgb, var(--border) 40%, transparent); }
  .search-settings-back { background: none; border: none; color: var(--text-2); cursor: pointer; padding: 6px; border-radius: 8px; display: flex; align-items: center; justify-content: center; }
  .search-settings-back:hover { background: var(--hover); color: var(--text-1); }
  .search-settings-title { font-size: 16px; font-weight: 700; color: var(--text-1); letter-spacing: -0.3px; }
  .search-settings-done { background: none; border: none; color: var(--accent); cursor: pointer; padding: 6px; border-radius: 8px; font-weight: 600; font-size: 13px; font-family: inherit; }
  .search-settings-done:hover { background: color-mix(in srgb, var(--accent) 10%, transparent); }

  .search-settings-section { padding: 14px 18px; }
  .search-settings-section:not(:first-child) { border-top: 1px solid color-mix(in srgb, var(--border) 30%, transparent); }
  .search-settings-section-title { font-size: 11px; font-weight: 800; color: var(--text-3); text-transform: uppercase; letter-spacing: .5px; margin-bottom: 12px; display: block; }

  .search-settings-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .search-settings-item { display: flex; align-items: center; gap: 12px; padding: 12px 14px; border-radius: 12px; border: 1px solid var(--border); background: var(--bg-3); cursor: pointer; transition: .15s; }
  .search-settings-item:hover { border-color: var(--border-hover); background: var(--hover); }
  .search-settings-item.active { border-color: var(--c, var(--accent)); background: color-mix(in srgb, var(--c, var(--accent)) 12%, transparent); box-shadow: 0 0 0 1px var(--c, var(--accent)); }
  .search-settings-item-icon { display: flex; align-items: center; justify-content: center; width: 34px; height: 34px; border-radius: 10px; background: color-mix(in srgb, var(--c, var(--accent)) 12%, var(--bg-3)); color: var(--c, var(--accent)); flex-shrink: 0; border: 1px solid color-mix(in srgb, var(--c, var(--accent)) 25%, transparent); }
  .search-settings-item-name { font-size: 14px; font-weight: 700; color: var(--text-1); }
  .search-settings-item-desc { font-size: 11px; color: var(--text-3); margin-top: 2px; }
  .search-settings-check { color: var(--c, var(--accent)); flex-shrink: 0; margin-left: auto; }

  .search-settings-footer { padding: 16px 18px; border-top: 1px solid color-mix(in srgb, var(--border) 30%, transparent); }
  .search-settings-footer-text { font-size: 12px; color: var(--text-3); line-height: 1.5; margin: 0; }

  @media (max-width: 600px) {
    .search-root { padding: 16px; }
    .search-grid { grid-template-columns: 1fr 1fr; }
    .search-settings-panel { width: 92vw; margin: 12px; }
    .search-settings-grid { grid-template-columns: 1fr; }
  }
</style>
