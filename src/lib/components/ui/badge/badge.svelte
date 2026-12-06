<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { HTMLAnchorAttributes } from 'svelte/elements';
	import { type Variant, badgeVariants } from './index.ts';
	import { cn } from '#lib/utils.ts';

	type Props = HTMLAnchorAttributes & { variant?: Variant; children?: Snippet };

	let { class: className, href, variant = 'default', children, ...rest }: Props = $props();
</script>

<svelte:element
	this={href ? 'a' : 'span'}
	{href}
	class={cn(badgeVariants({ variant }), className)}
	{...rest}
>
	{@render children?.()}
</svelte:element>
