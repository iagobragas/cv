<script lang="ts">
	import { Button as ButtonPrimitive } from 'bits-ui';
	import { type Props, buttonVariants } from './index.ts';
	import { cn } from '#lib/utils.ts';

	let { class: className, variant = 'default', size = 'default', ...rest }: Props = $props();

	// `type` is only valid on <button>; links (href) must not get it.
	const rootProps = $derived(
		(rest.href ? rest : { type: 'button', ...rest }) as ButtonPrimitive.RootProps
	);
</script>

<ButtonPrimitive.Root {...rootProps} class={cn(buttonVariants({ variant, size }), className)} />
