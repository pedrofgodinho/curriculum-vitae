<script lang="ts">
	import type { TextData } from '$lib/types.js'
	import Md from './Md.svelte'

	let { data }: { data: TextData } = $props()
</script>

<div class="space-y-4 max-w-[72ch]">
	{#each data as paragraph}
		<p class="text-neutral-200 leading-relaxed text-base"><Md text={paragraph} /></p>
	{/each}
</div>
