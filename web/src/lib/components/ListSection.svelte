<script lang="ts">
	import type { ListData } from '$lib/types.js'
	import Md from './Md.svelte'

	let { data }: { data: ListData } = $props()
</script>

<ul class="list-disc pl-5 space-y-2 text-base leading-relaxed text-neutral-200 marker:text-[var(--accent)]">
	{#each data as item}
		<li><Md text={item} /></li>
	{/each}
</ul>
