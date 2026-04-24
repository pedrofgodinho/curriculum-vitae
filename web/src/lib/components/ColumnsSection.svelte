<script lang="ts">
	import type { ColumnsData } from '$lib/types.js'
	import Md from './Md.svelte'

	let { data }: { data: ColumnsData } = $props()
</script>

<dl class="space-y-3.5 text-sm">
	{#each data.items as item}
		<div class="grid sm:grid-cols-[170px_1fr] gap-x-6 gap-y-1 items-baseline">
			{#if item.c1}
				<dt class={data.bold === 'c1' ? 'font-medium text-neutral-100' : 'text-neutral-400'}>
					<Md text={item.c1} />
				</dt>
			{:else}
				<dt></dt>
			{/if}
			<dd class="min-w-0 leading-relaxed">
				{#if item.c2}
					<span class={data.bold === 'c2' ? 'font-medium text-neutral-100' : 'text-neutral-300'}>
						<Md text={item.c2} />
					</span>
				{/if}
				{#if item.c3}
					<span class="ml-2 {data.bold === 'c3' ? 'font-medium text-neutral-100' : 'text-neutral-400'}">
						<Md text={item.c3} />
					</span>
				{/if}
				{#if item.details}
					<p class="text-neutral-400 mt-1"><Md text={item.details} /></p>
				{/if}
			</dd>
		</div>
	{/each}
</dl>
