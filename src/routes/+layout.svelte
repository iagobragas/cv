<script lang="ts">
	import Navbar from '#lib/components/portfolio/Navbar.svelte';
	import { createResumeI18n } from '#lib/data/resume.ts';
	import { setResumeContext } from '#lib/data/resume-context.ts';
	import '../app.css';
	import { ModeWatcher } from 'mode-watcher';
	import { untrack } from 'svelte';
	import type { LayoutProps } from './$types';

	let { data, children }: LayoutProps = $props();

	// The server-resolved language only seeds the store; the toggle updates it client-side.
	const resumeI18n = createResumeI18n(untrack(() => data.language));
	setResumeContext(resumeI18n);
</script>

<ModeWatcher defaultMode="dark" />
<div
	class="relative mx-auto min-h-screen max-w-2xl bg-background px-6 py-12 font-sans antialiased sm:py-24"
>
	{@render children?.()}
	<Navbar />
</div>
