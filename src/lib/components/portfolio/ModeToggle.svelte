<script lang="ts">
	import Sun from '@lucide/svelte/icons/sun';
	import Moon from '@lucide/svelte/icons/moon';

	import { toggleMode } from 'mode-watcher';
	import { Button } from '#lib/components/ui/button/index.ts';
	import { getResumeContext } from '#lib/data/resume-context.ts';

	const { messages } = getResumeContext();
</script>

<Button
	onclick={toggleMode}
	aria-label={$messages.toggleThemeAria}
	variant="ghost"
	size="icon"
	class="rounded-full"
>
	<Sun
		class="h-[1.2rem] w-[1.2rem] scale-100 rotate-0 transition-all dark:scale-0 dark:-rotate-90"
	/>
	<Moon
		class="absolute h-[1.2rem] w-[1.2rem] scale-0 rotate-90 transition-all dark:scale-100 dark:rotate-0"
	/>
	<span class="sr-only">{$messages.toggleThemeAria}</span>
</Button>
