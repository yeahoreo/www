<script>
	import Glyph from '$lib/components/Glyph.svelte';
	import PlaceholderFrame from '$lib/components/PlaceholderFrame.svelte';
	import SolarSystem from '$lib/components/SolarSystem.svelte';

	let { data } = $props();

	let view = $state('orbit');
</script>

<main class="gallery" class:show-list={view === 'list'}>
	<div class="top">
		<h1>
			projects<span class="count" aria-label="{data.projects.length} projects">
				[{data.projects.length}]
			</span>
		</h1>

		<div class="toggle" role="group" aria-label="view">
			<button type="button" class:on={view === 'orbit'} aria-pressed={view === 'orbit'} onclick={() => (view = 'orbit')}>orbit</button>
			<button type="button" class:on={view === 'list'} aria-pressed={view === 'list'} onclick={() => (view = 'list')}>list</button>
		</div>
	</div>

	<div class="orbit-view">
		<SolarSystem projects={data.projects} explore />
	</div>

	<div class="grid">
		{#each data.projects as project (project.slug)}
			<a class="card reveal-link" href={`/projects/${project.slug}`}>
				<div class="thumb">
					<PlaceholderFrame pattern={project.pattern} accent={project.accent} image={project.slides[0]?.image} />
				</div>
				<h2 class="reveal-title">{project.title}<Glyph glyph="->" /></h2>
				<p class="summary">{project.summary}</p>
			</a>
		{/each}
	</div>
</main>

<style>
	.gallery {
		width: 100%;
		padding: 0 var(--gutter-wide) 5rem;
	}

	/* the orbit view uses the full height of the window, so no extra space under it */
	.gallery:not(.show-list) {
		padding-bottom: 0;
	}

	.top {
		display: flex;
		align-items: baseline;
		justify-content: space-between;
		gap: 1rem;
	}

	.toggle {
		display: flex;
		gap: 1.5rem;
		font-family: var(--font-mono);
		font-size: 1.05rem;
	}

	.toggle button {
		color: var(--ink-muted);
		transition: color 0.3s ease;
	}

	.toggle button:hover,
	.toggle button:focus-visible,
	.toggle button.on {
		color: var(--ink-strong);
	}

	.toggle button:focus-visible {
		outline: 1px solid var(--ink-muted);
		outline-offset: 0.3em;
	}

	.grid {
		display: none;
		grid-template-columns: repeat(auto-fill, minmax(22rem, 1fr));
		gap: 2.25rem 2rem;
	}

	.show-list .grid {
		display: grid;
	}

	.show-list .orbit-view {
		display: none;
	}

	.card {
		display: block;
	}

	.thumb {
		position: relative;
		z-index: 1;
	}

	.thumb::after {
		content: '';
		position: absolute;
		inset: 0;
		border: 2px solid var(--surface-2);
		opacity: 0;
		z-index: -1;
		transition:
			inset 0.14s ease,
			opacity 0.14s ease;
	}

	.card:hover .thumb::after,
	.card:focus-visible .thumb::after {
		inset: -0.45rem;
		opacity: 1;
	}

	h2 {
		font-size: 1.6rem;
		margin: 0.7rem 0 0.2rem;
		color: var(--ink-base);
	}

	.summary {
		margin: 0;
		font-size: 1rem;
		line-height: 1.5;
		color: var(--ink-soft);
	}

	@media (max-width: 850px) {
		.gallery {
			padding: 0 var(--gutter-narrow) 4rem;
		}

		.grid {
			grid-template-columns: 1fr;
		}
	}
</style>
