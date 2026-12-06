<script lang="ts">
	import type { Snippet } from 'svelte';
	import { cn } from '#lib/utils.ts';

	type DockState = { mouseX: number; magnification: number; distance: number };

	interface Props {
		class?: string;
		magnification?: number;
		distance?: number;
		direction?: 'top' | 'middle' | 'bottom';
		children: Snippet<[DockState]>;
	}

	let {
		class: className = '',
		magnification = 60,
		distance = 140,
		direction = 'middle',
		children
	}: Props = $props();

	let mouseX = $state(Infinity);
</script>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
	onmousemove={(e) => (mouseX = e.clientX)}
	onmouseleave={() => (mouseX = Infinity)}
	class={cn(
		'mx-auto mt-8 flex h-[58px] w-max gap-2 rounded-2xl border p-2 backdrop-blur-md supports-backdrop-blur:bg-white/10 supports-backdrop-blur:dark:bg-black/10',
		{
			'items-start': direction === 'top',
			'items-center': direction === 'middle',
			'items-end': direction === 'bottom'
		},
		className
	)}
>
	{@render children({ mouseX, magnification, distance })}
</div>
