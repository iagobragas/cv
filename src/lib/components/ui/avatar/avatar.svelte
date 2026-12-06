<script lang="ts">
	import { Avatar as AvatarPrimitive } from 'bits-ui';
	import { cn } from '#lib/utils.ts';

	let { class: className, ...rest }: AvatarPrimitive.RootProps = $props();
</script>

<AvatarPrimitive.Root
	class={cn('relative flex h-10 w-10 shrink-0 overflow-hidden rounded-full', className)}
	{...rest}
/>
