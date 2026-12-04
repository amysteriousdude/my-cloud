<!-- hello there, tf u doing on my code???? -->
<script lang="ts">
  import { IconSearch, IconPhoto, IconVideo, IconNews, IconLetterX, IconLoader2, IconGlobe, IconBolt, IconLayoutList } from '@tabler/icons-svelte';

  type Provider = { id: string; label: string; icon: any; color: string };
  const PROVIDERS: Provider[] = [
    { id: 'google',   label: 'Google',   icon: IconGlobe,   color: '#4285f4' },
    { id: 'bing',     label: 'Bing',     icon: IconBolt,     color: '#00a4ef' },
    { id: 'duckduckgo', label: 'DuckDuckGo', icon: IconLayoutList, color: '#de5833' },
  ];

  type Mode = 'web' | 'image' | 'video' | 'news';
  const MODES: { id: Mode; label: string; icon: any }[] = [
    { id: 'web',   label: 'Web',   icon: IconGlobe },
    { id: 'image', label: 'Images', icon: IconPhoto },
    { id: 'video', label: 'Video',  icon: IconVideo },
    { id: 'news',  label: 'News',   icon: IconNews },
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

  function fetchTimeout(url: string, ms = 15000) {
    const c = new AbortController();
    const t = setTimeout(() => c.abort(), ms);
    return fetch(url, { signal: c.signal }).finally(() => clearTimeout(t));
  }

  async function doSearch(q: string, prov: Provider, m: Mode) {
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

  function go() { if (query.trim()) doSearch(query.trim(), provider, mode); }
  function changeProv(p: Provider) { provider = p; if (query.trim()) doSearch(query.trim(), p, mode); }
  function changeMode(m: Mode) { mode = m; if (query.trim()) doSearch(query.trim(), provider, m); }
  function nextPage() { page += 1; go(); }
  function prevPage() { if (page > 0) { page -= 1; go(); } }

  $effect(() => {
    const t = setTimeout(() => { if (query.trim()) go(); }, 250);
    return () => clearTimeout(t);
  });
</script>

<div class="search-root">
  <div class="search-header">
    <div class="search-title"><IconSearch size={20} stroke={1.8} /><span>Search</span></div>
    <p class="search-sub">Web search powered by Yonderly. Pick any provider.</p>
  </div>

  <div class="search-bar-row">
    <div class="search-input-wrap">
      <IconSearch size={16} stroke={1.8} />
      <input
        class="search-input"
        placeholder="Search the web… (e.g. raspberry pi 5 review)"
        bind:value={query}
        onkeydown={(e) => { if (e.key === 'Enter') { e.preventDefault(); go(); } }}
        autocomplete="off"
        spellcheck="false"
      />
      {#if query}<button class="search-clear" onclick={() => { query = ''; results = []; error = null; }}><IconLetterX size={14} stroke={2} /></button>{/if}
      <button class="search-go" onclick={go} disabled={loading || !query.trim()}>
        {#if loading}<IconLoader2 size={16} stroke={2} class="spin" />{:else}Go{/if}
      </button>
    </div>

    <div class="search-provider-pills">
      {#each PROVIDERS as p}
        <button class="search-pill" class:active={provider.id === p.id} style={p.color ? `--c:${p.color}` : ''} onclick={() => changeProv(p)}>
          {#if p.icon}<p.icon size={14} stroke={1.8} />{/if} {p.label}
        </button>
      {/each}
    </div>
  </div>

  <div class="search-mode-pills">
    {#each MODES as m}
      <button class="search-mode" class:active={mode === m.id} onclick={() => changeMode(m.id as Mode)}>
        {#if m.icon}<m.icon size={15} stroke={1.7} />{/if} {m.label}
      </button>
    {/each}
  </div>

  <div class="search-results">
    {#if loading}
      <div class="search-loading"><IconLoader2 size={28} stroke={1.5} class="spin" /><span>Searching…</span></div>
    {:else if error}
      <div class="search-empty"><IconX size={44} stroke={1} /><span class="search-empty-title">{error}</span><button class="search-retry" onclick={go}>Try again</button></div>
    {:else if results.length === 0}
      <div class="search-empty"><IconGlobe size={44} stroke={1} /><span class="search-empty-title">No results</span><p class="search-empty-sub">Try another query or provider.</p></div>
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
            <button class="search-related-chip" onclick={() => { query = rel; go(); }}>{rel}</button>
          {/each}
        </div>
      {/if}
    {/if}
  </div>
</div>

<style>
  .search-root { padding: 24px 32px; max-width: 1000px; margin: 0 auto; height: 100%; display: flex; flex-direction: column; }
  .search-header { margin-bottom: 18px; }
  .search-title { display: flex; align-items: center; gap: 10px; font-size: 22px; font-weight: 700; color: var(--text-1); }
  .search-sub { color: var(--text-3); font-size: 13px; margin-top: 4px; }

  .search-bar-row { display: flex; gap: 12px; margin-bottom: 10px; align-items: flex-end; }
  .search-input-wrap { flex: 1; min-width: 220px; display: flex; align-items: center; gap: 8px; background: var(--bg-3); border: 1px solid var(--border); border-radius: 10px; padding: 0 12px; position: relative; transition: border-color .15s; }
  .search-input-wrap:focus-within { border-color: var(--accent); }
  .search-input-wrap :global(svg) { color: var(--text-3); flex-shrink: 0; }
  .search-input { flex: 1; background: none; border: none; outline: none; color: var(--text-1); font-size: 14px; font-family: 'Geist', sans-serif; padding: 10px 0; }
  .search-input::placeholder { color: var(--text-3); }
  .search-clear { background: none; border: none; color: var(--text-3); cursor: pointer; padding: 4px; border-radius: 4px; transition: .13s; display: flex; }
  .search-clear:hover { color: var(--text-1); background: var(--hover); }
  .search-go { display: flex; align-items: center; gap: 6px; padding: 0 18px; border-radius: 10px; border: none; background: var(--accent); color: #fff; font-size: 13px; font-weight: 600; font-family: 'Geist', sans-serif; cursor: pointer; transition: .15s; white-space: nowrap; }
  .search-go:hover { opacity: .9; }
  .search-go:disabled { opacity: .5; cursor: not-allowed; }

  .search-provider-pills { display: flex; gap: 6px; flex-wrap: wrap; }
  .search-pill { display: inline-flex; align-items: center; gap: 6px; padding: 6px 11px; border-radius: 8px; border: 1px solid var(--border); background: var(--bg-3); color: var(--text-2); font-size: 11.5px; font-weight: 500; font-family: 'Geist', sans-serif; cursor: pointer; transition: .13s; white-space: nowrap; }
  .search-pill:hover { border-color: var(--border-hover); color: var(--text-1); }
  .search-pill.active { border-color: var(--c, var(--accent)); color: var(--c, var(--accent)); background: color-mix(in srgb, var(--c, var(--accent)) 10%, transparent); }

  .search-mode-pills { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 14px; }
  .search-mode { display: inline-flex; align-items: center; gap: 6px; padding: 5px 11px; border-radius: 8px; border: 1px solid var(--border); background: var(--bg-3); color: var(--text-2); font-size: 11.5px; font-weight: 500; font-family: 'Geist', sans-serif; cursor: pointer; transition: .13s; white-space: nowrap; }
  .search-mode:hover { border-color: var(--border-hover); color: var(--text-1); }
  .search-mode.active { border-color: var(--accent); color: var(--accent); background: color-mix(in srgb, var(--accent) 10%, transparent); }

  .search-results { flex: 1; overflow-y: auto; display: flex; flex-direction: column; gap: 10px; padding-bottom: 40px; }
  .search-loading, .search-empty { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 12px; padding: 70px 0; color: var(--text-3); font-size: 14px; text-align: center; }
  .search-empty-title { font-size: 14px; font-weight: 600; color: var(--text-1); }
  .search-empty-sub { font-size: 12.5px; color: var(--text-3); margin-top: 4px; }
  .search-retry { margin-top: 10px; background: var(--accent); color: #fff; border: none; border-radius: 6px; padding: 6px 14px; font-size: 12px; font-weight: 600; cursor: pointer; font-family: inherit; }
  .search-retry:hover { opacity: .9; }

  .search-stats { display: flex; align-items: center; gap: 10px; font-size: 12px; color: var(--text-3); font-family: 'Geist Mono', monospace; margin-bottom: 10px; flex-wrap: wrap; }
  .search-npt { color: var(--text-2); }
  .search-time { color: var(--accent); }
  .search-sep { opacity: .6; }
  .search-page { background: var(--bg-2); border: 1px solid var(--border); color: var(--text-1); padding: 2px 10px; border-radius: 6px; font-size: 11.5px; cursor: pointer; font-family: inherit; }
  .search-page:hover { border-color: var(--accent); }
  .search-page:disabled { opacity: .4; cursor: not-allowed; }

  .search-list { display: flex; flex-direction: column; gap: 8px; }
  .search-card { background: var(--bg-3); border: 1px solid var(--border); border-radius: 12px; padding: 14px 16px; transition: border-color .15s; }
  .search-card:hover { border-color: var(--border-hover); }
  .search-card-head { display: flex; align-items: flex-start; gap: 10px; margin-bottom: 6px; }
  .search-card-title { font-size: 15px; font-weight: 700; color: var(--text-1); margin: 0; line-height: 1.35; flex: 1; }
  .search-card-title a { color: var(--text-1); text-decoration: none; }
  .search-card-title a:hover { text-decoration: underline; color: var(--accent); }
  .search-prov-badge { display: inline-block; font-size: 9px; font-weight: 700; color: var(--c, var(--accent)); border: 1px solid color-mix(in srgb, var(--c, var(--accent)) 35%, transparent); background: color-mix(in srgb, var(--c, var(--accent)) 8%, transparent); padding: 1px 7px; border-radius: 6px; flex-shrink: 0; margin-top: 2px; }
  .search-card-desc { font-size: 13px; color: var(--text-2); line-height: 1.5; margin: 0 0 8px 0; }
  .search-card-foot { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
  .search-card-url { font-size: 11.5px; color: var(--text-3); font-family: 'Geist Mono', monospace; flex: 1; }
  .search-card-date { font-size: 10.5px; color: var(--text-3); font-style: italic; }

  .search-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 14px; }
  .search-card-img { background: var(--bg-2); border: 1px solid var(--border); border-radius: 12px; overflow: hidden; display: flex; flex-direction: column; height: 240px; }
  .search-img-wrap { position: relative; width: 100%; height: 150px; overflow: hidden; display: flex; align-items: center; justify-content: center; background: var(--bg-3); cursor: pointer; }
  .search-img-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .search-card-img .search-card-body { padding: 10px 12px; flex: 1; display: flex; flex-direction: column; }
  .search-card-img .search-card-title { font-size: 13px; font-weight: 700; color: var(--text-1); line-height: 1.4; margin-bottom: 4px; }
  .search-card-img .search-card-title a { color: var(--text-1); }
  .search-card-img .search-card-meta { font-size: 10.5px; color: var(--text-3); font-family: 'Geist Mono', monospace; line-height: 1.4; }

  .search-related { margin-top: 6px; }
  .search-related-label { font-size: 11px; font-weight: 700; color: var(--text-3); text-transform: uppercase; letter-spacing: .5px; margin-bottom: 6px; display: block; }
  .search-related-chip { display: inline-block; padding: 4px 10px; border-radius: 999px; border: 1px solid var(--border); background: var(--bg-3); color: var(--text-2); font-size: 11.5px; cursor: pointer; transition: .13s; margin-right: 6px; margin-bottom: 6px; }
  .search-related-chip:hover { border-color: var(--accent); color: var(--accent); }

  :global(.spin) { animation: spin 1s linear infinite; }
  @keyframes spin { from { transform: rotate(0) } to { transform: rotate(360) } }

  @media (max-width: 600px) {
    .search-root { padding: 16px; }
    .search-bar-row { flex-direction: column; align-items: stretch; }
    .search-provider-pills { justify-content: center; }
    .search-mode-pills { justify-content: center; }
    .search-grid { grid-template-columns: 1fr 1fr; }
  }
</style>
