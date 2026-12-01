<script lang="ts">
	import { onMount, tick } from 'svelte';
	import { LANDING, type LandingLang } from '$lib/i18n/landing';
	import { preferences } from '$lib/stores/app';

	let { lang }: { lang: LandingLang } = $props();
	const copy = $derived(LANDING[lang]);

	let headerEl = $state<HTMLElement | null>(null);
	let showDemo = $state(true);
	let showHow = $state(true);
	let shortHow = $state(false);
	let shortLang = $state(false);
	let tightName = $state(false);
	let fitting = false;

	function setLang(next: LandingLang) {
		preferences.set({ language: next });
	}

	function overflows() {
		if (!headerEl) return false;
		return headerEl.scrollWidth > headerEl.clientWidth + 1;
	}

	async function fit() {
		if (fitting || !headerEl) return;
		fitting = true;
		showDemo = true;
		showHow = true;
		shortHow = false;
		shortLang = false;
		tightName = false;
		await tick();
		if (overflows()) showDemo = false;
		await tick();
		if (overflows()) shortLang = true;
		await tick();
		if (overflows()) shortHow = true;
		await tick();
		if (overflows()) showHow = false;
		await tick();
		if (overflows()) tightName = true;
		fitting = false;
	}

	onMount(() => {
		const el = headerEl;
		void fit();
		if (!el) return;
		const observer = new ResizeObserver(() => {
			void fit();
		});
		observer.observe(el);
		return () => observer.disconnect();
	});

	$effect(() => {
		lang;
		if (headerEl) void fit();
	});
</script>

<header class="site-header" class:is-tight={tightName} bind:this={headerEl}>
	<a class="site-brand" href="/#top">
		<span class="site-mark" aria-hidden="true"></span>
		<span class="site-name">YourHealthMatch</span>
	</a>
	<nav class="site-nav" aria-label="Page">
		{#if showHow}
			<a href="/#how">{shortHow ? copy.navHowShort : copy.navHow}</a>
		{/if}
		<div class="site-lang" role="group" aria-label={copy.langLabel}>
			<button type="button" class:on={lang === 'DE'} onclick={() => setLang('DE')}>
				{shortLang ? 'DE' : 'Deutsch'}
			</button>
			<button type="button" class:on={lang === 'EN'} onclick={() => setLang('EN')}>
				{shortLang ? 'EN' : 'English'}
			</button>
		</div>
		{#if showDemo}
			<a class="site-cta site-nav-cta" href="/#demo">{copy.heroCta}</a>
		{/if}
	</nav>
</header>
