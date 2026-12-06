<script lang="ts">
	import { Tooltip as TooltipPrimitive } from 'bits-ui';
	import { cn } from '#lib/utils.ts';

	let { class: className, sideOffset = 4, ...rest }: TooltipPrimitive.ContentProps = $props();
</script>

<TooltipPrimitive.Content
	{sideOffset}
	class={cn(
		'z-50 overflow-hidden rounded-md border bg-popover px-3 py-1.5 text-sm text-popover-foreground shadow-md',
		className
	)}
	{...rest}
/>
