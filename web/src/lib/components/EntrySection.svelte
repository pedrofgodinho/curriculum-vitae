<script lang="ts">
	import type { EntryData } from '$lib/types.js'
	import Md from './Md.svelte'

	let { data }: { data: EntryData } = $props()
</script>

<div class="space-y-8">
	{#each data as row, i}
		<div class={i > 0 ? 'pt-6 border-t border-neutral-800/80' : ''}>
			{#if row.entries}
				<!-- Grouped entry: multiple roles/degrees at one org -->
				<div class="flex flex-wrap items-baseline justify-between gap-x-4 gap-y-1 mb-3.5">
					<span class="font-semibold text-base sm:text-lg text-white">{row.org}</span>
					{#if row.location}
						<span class="text-sm text-neutral-400 shrink-0">{row.location}</span>
					{/if}
				</div>
				<div class="space-y-5">
					{#each row.entries as entry}
						<div>
							<div class="flex flex-wrap items-baseline justify-between gap-x-4 gap-y-0.5">
								<span class="text-base font-medium text-neutral-100">{entry.title}</span>
								{#if entry.date}
									<span class="text-sm font-mono tabular-nums text-neutral-400 shrink-0">{entry.date}</span>
								{/if}
							</div>
							{#if entry.details?.length}
								<ul class="mt-2.5 list-disc pl-5 space-y-1.5 text-sm leading-relaxed text-neutral-300 marker:text-[var(--accent)]">
									{#each entry.details as detail}
										<li><Md text={detail} /></li>
									{/each}
								</ul>
							{/if}
						</div>
					{/each}
				</div>
			{:else}
				<!-- Single entry -->
				<div class="flex flex-wrap items-baseline justify-between gap-x-4 gap-y-0.5">
					<span class="font-semibold text-base sm:text-lg text-white">{row.title ?? row.org}</span>
					{#if row.date}
						<span class="text-sm font-mono tabular-nums text-neutral-400 shrink-0">{row.date}</span>
					{/if}
				</div>
				{#if row.org && row.title}
					<p class="text-sm text-neutral-400 mt-1">
						{[row.org, row.location].filter(Boolean).join(', ')}
					</p>
				{:else if row.location}
					<p class="text-sm text-neutral-400 mt-1">{row.location}</p>
				{/if}
				{#if row.details?.length}
					<ul class="mt-2.5 list-disc pl-5 space-y-1.5 text-sm leading-relaxed text-neutral-300 marker:text-[var(--accent)]">
						{#each row.details as detail}
							<li><Md text={detail} /></li>
						{/each}
					</ul>
				{/if}
			{/if}
		</div>
	{/each}
</div>
