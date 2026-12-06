<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { Attachment } from 'svelte/attachments';
	import { cn } from '#lib/utils.ts';

	interface Props {
		duration?: number;
		delay?: number;
		yOffset?: number;
		inViewMargin?: string;
		blur?: string;
		once?: boolean;
		class?: string;
		children?: Snippet;
	}

	let {
		duration = 0.4,
		delay = 0,
		yOffset = 8,
		inViewMargin = '-20px',
		blur = '2px',
		once = true,
		class: className = '',
		children
	}: Props = $props();

	let visible = $state(false);

	const inView: Attachment<HTMLElement> = (node) => {
		const observer = new IntersectionObserver(
			([entry]) => {
				visible = entry.isIntersecting;
				if (visible && once) observer.disconnect();
			},
			{ rootMargin: inViewMargin }
		);
		observer.observe(node);
		return () => observer.disconnect();
	};
</script>

<div
	{@attach inView}
	class={cn('motion-reduce:transition-none', className)}
	style:opacity={visible ? 1 : 0}
	style:transform={visible ? 'none' : `translateY(${yOffset}px)`}
	style:filter={visible ? 'blur(0px)' : `blur(${blur})`}
	style:transition-property="opacity, transform, filter"
	style:transition-timing-function="cubic-bezier(0, 0, 0.58, 1)"
	style:transition-duration="{duration}s"
	style:transition-delay="{0.04 + delay}s"
>
	{@render children?.()}
</div>
