<script lang="ts">
	import type { Meta } from '$lib/types.js'

	let { meta }: { meta: Meta } = $props()
</script>

<header class="pb-10 sm:pb-12 border-b border-neutral-800 flex flex-col-reverse sm:flex-row sm:items-center justify-between gap-8 sm:gap-10">
	<div class="flex-1 min-w-0">
		<h1 class="text-4xl sm:text-5xl font-semibold text-white tracking-tight">{meta.name}</h1>
		<p class="text-base sm:text-lg text-neutral-200 mt-3 font-medium">{meta.title}</p>
		{#if meta.affiliation?.department || meta.affiliation?.institution}
			<p class="text-sm text-neutral-400 mt-1.5">
				{[meta.affiliation.department, meta.affiliation.institution].filter(Boolean).join(', ')}
			</p>
		{/if}

		<div class="flex flex-wrap items-center gap-x-6 gap-y-3 mt-6 text-sm">
			{#if meta.contact?.email}
				<a
					href="mailto:{meta.contact.email}"
					class="inline-flex items-center gap-2 text-neutral-200 hover:text-white border-b border-neutral-700 hover:border-[var(--accent)] pb-0.5 transition-colors"
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="size-4 shrink-0 text-neutral-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
						<rect width="20" height="16" x="2" y="4" rx="2" />
						<path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
					</svg>
					{meta.contact.email}
				</a>
			{/if}

			{#if meta.links?.github}
				<a
					href="https://github.com/{meta.links.github}"
					target="_blank"
					rel="noopener noreferrer"
					class="inline-flex items-center gap-2 text-neutral-200 hover:text-white border-b border-neutral-700 hover:border-[var(--accent)] pb-0.5 transition-colors"
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="size-4 shrink-0 text-neutral-400" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
						<path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z" />
					</svg>
					GitHub
				</a>
			{/if}

			{#if meta.links?.linkedin}
				<a
					href="https://linkedin.com/in/{meta.links.linkedin}"
					target="_blank"
					rel="noopener noreferrer"
					class="inline-flex items-center gap-2 text-neutral-200 hover:text-white border-b border-neutral-700 hover:border-[var(--accent)] pb-0.5 transition-colors"
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="size-4 shrink-0 text-neutral-400" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
						<path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z" />
					</svg>
					LinkedIn
				</a>
			{/if}

			{#if meta.links?.scholar}
				<a
					href="https://scholar.google.com/citations?user={meta.links.scholar}"
					target="_blank"
					rel="noopener noreferrer"
					class="inline-flex items-center gap-2 text-neutral-200 hover:text-white border-b border-neutral-700 hover:border-[var(--accent)] pb-0.5 transition-colors"
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="size-4 shrink-0 text-neutral-400" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
						<path d="M12 24a7 7 0 1 1 0-14 7 7 0 0 1 0 14zm0-24L0 9.5l4.838 3.94A8 8 0 0 1 12 9a8 8 0 0 1 7.162 4.44L24 9.5z" />
					</svg>
					Scholar
				</a>
			{/if}

			{#if meta.links?.orcid}
				<a
					href="https://orcid.org/{meta.links.orcid}"
					target="_blank"
					rel="noopener noreferrer"
					class="inline-flex items-center gap-2 text-neutral-200 hover:text-white border-b border-neutral-700 hover:border-[var(--accent)] pb-0.5 transition-colors"
				>
					<span class="text-xs font-mono font-semibold text-neutral-400 leading-none">iD</span>
					ORCID
				</a>
			{/if}

			{#if meta.links?.repo}
				<a
					href="https://github.com/{meta.links.repo}"
					target="_blank"
					rel="noopener noreferrer"
					class="inline-flex items-center gap-2 text-neutral-200 hover:text-white border-b border-neutral-700 hover:border-[var(--accent)] pb-0.5 transition-colors"
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="size-4 shrink-0 text-neutral-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
						<polyline points="16 18 22 12 16 6" />
						<polyline points="8 6 2 12 8 18" />
					</svg>
					Source
				</a>
			{/if}
		</div>
	</div>

	<div class="flex flex-row sm:flex-col items-center sm:items-end gap-4 sm:gap-2.5 shrink-0">
		{#if meta.photo?.web !== false && meta.photo?.file}
			<img
				src="/{meta.photo.file}"
				alt={meta.name}
				class="size-24 sm:size-28 rounded-sm object-cover border border-neutral-700 bg-neutral-900"
			/>
		{/if}

		{#if meta.links?.repo}
			<a
				href="/cv.pdf"
				target="_blank"
				rel="noopener noreferrer"
				class="inline-flex items-center justify-center gap-2 w-auto sm:w-28 px-3 py-1.5 text-sm font-medium bg-[var(--accent)] text-white rounded-sm hover:opacity-90 transition-opacity"
			>
				<svg xmlns="http://www.w3.org/2000/svg" class="size-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
					<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
					<polyline points="7 10 12 15 17 10" />
					<line x1="12" x2="12" y1="15" y2="3" />
				</svg>
				PDF
			</a>
		{/if}
	</div>
</header>
