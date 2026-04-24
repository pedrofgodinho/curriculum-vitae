<script lang="ts">
	import Header from '$lib/components/Header.svelte'
	import EntrySection from '$lib/components/EntrySection.svelte'
	import ColumnsSection from '$lib/components/ColumnsSection.svelte'
	import ListSection from '$lib/components/ListSection.svelte'
	import TextSection from '$lib/components/TextSection.svelte'
	import type { PageData } from './$types.js'

	let { data }: { data: PageData } = $props()
</script>

<svelte:head>
	<title>{data.meta.name} — CV</title>
	<meta name="description" content="Curriculum vitae for {data.meta.name}" />
</svelte:head>

<div class="border-t-2 border-[var(--accent)]">
	<div class="max-w-6xl mx-auto px-6 sm:px-10 lg:px-12 py-14 sm:py-20">
		<Header meta={data.meta} />

		<main>
			{#each data.meta.sections as section, i}
				{@const sectionData = data.sections[section.module]}
				{#if sectionData}
					<section
						class="py-10 sm:py-12 grid sm:grid-cols-[190px_1fr] lg:grid-cols-[220px_1fr] gap-x-10 gap-y-4 {i < data.meta.sections.length - 1 ? 'border-b border-neutral-800' : ''}"
					>
						<h2 class="flex items-baseline gap-2.5 text-sm font-mono sm:pt-0.5">
							<span class="text-[var(--accent)] tabular-nums text-xs">{String(i + 1).padStart(2, '0')}</span>
							<span class="text-neutral-300 font-medium">{section.title}</span>
						</h2>
						<div class="min-w-0">
							{#if sectionData.type === 'entry'}
								<EntrySection data={sectionData.data} />
							{:else if sectionData.type === 'columns'}
								<ColumnsSection data={sectionData.data} />
							{:else if sectionData.type === 'list'}
								<ListSection data={sectionData.data} />
							{:else if sectionData.type === 'text'}
								<TextSection data={sectionData.data} />
							{/if}
						</div>
					</section>
				{/if}
			{/each}
		</main>
	</div>
</div>
