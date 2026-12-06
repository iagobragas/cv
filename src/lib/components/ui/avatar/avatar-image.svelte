<script lang="ts">
	import { Avatar as AvatarPrimitive } from 'bits-ui';
	import { cn } from '#lib/utils.ts';

	let { class: className, ...rest }: AvatarPrimitive.ImageProps = $props();
</script>

<AvatarPrimitive.Image class={cn('aspect-square h-full w-full', className)} {...rest} />
