<script lang="ts">
	import type { Snippet } from 'svelte';
	import { Spring } from 'svelte/motion';
	import { cn } from '#lib/utils.ts';

	const BASE_SIZE = 38;

	interface Props {
		magnification?: number;
		distance?: number;
		mouseX?: number;
		class?: string;
		children?: Snippet;
	}

	let {
		magnification = 60,
		distance = 160,
		mouseX = Infinity,
		class: className = '',
		children
	}: Props = $props();

	let iconElement: HTMLDivElement | undefined = $state();
	const width = new Spring(BASE_SIZE, { stiffness: 0.2, damping: 0.5 });

	// Grow linearly from BASE_SIZE (at `distance` px away) to `magnification` (under the cursor).
	$effect(() => {
		let target = BASE_SIZE;
		if (iconElement && Number.isFinite(mouseX)) {
			const bounds = iconElement.getBoundingClientRect();
			const offset = Math.abs(mouseX - bounds.x - bounds.width / 2);
			const t = Math.min(offset / distance, 1);
			target = magnification + (BASE_SIZE - magnification) * t;
		}
		width.target = target;
	});
</script>

<div
	bind:this={iconElement}
	style:width="{width.current}px"
	class={cn(
		'flex aspect-square cursor-pointer items-center justify-center rounded-full',
		className
	)}
>
	{@render children?.()}
</div>
