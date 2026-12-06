<script lang="ts">
	import type { Component } from 'svelte';
	type IconComponent = Component<{ class?: string; strokeWidth?: number }>;
	import Badge from '#lib/components/ui/badge/badge.svelte';
	import * as Avatar from '#lib/components/ui/avatar/index.ts';
	import { renderMarkdownSafe } from '#lib/markdown.ts';
	interface Props {
		title: string;
		description: string;
		dates: string;
		location: string;
		image?: string;
		links?: readonly {
			icon?: IconComponent;
			title: string;
			href: string;
		}[];
	}

	let { title, description, dates, location, image = '', links = [] }: Props = $props();

	let htmlDescription = $derived(renderMarkdownSafe(description));
</script>

<li class="relative ml-10 py-4">
	<div class="absolute top-2 -left-16 flex items-center justify-center rounded-full bg-white">
		<Avatar.Root class="m-auto size-12 border">
			<Avatar.Image src={image} alt={title} class="object-contain" />
			<Avatar.Fallback>{title[0]}</Avatar.Fallback>
		</Avatar.Root>
	</div>
	<div class="flex flex-1 flex-col justify-start gap-1">
		{#if dates}
			<time class="text-xs text-muted-foreground">{dates}</time>
		{/if}
		<h2 class="leading-none font-semibold">{title}</h2>
		{#if location}
			<p class="text-sm text-muted-foreground">{location}</p>
		{/if}
		{#if description}
			<span class="prose text-sm text-muted-foreground dark:prose-invert">
				<!-- HTML comes from the hardened markdown renderer -->
				<!-- eslint-disable-next-line svelte/no-at-html-tags -->
				{@html htmlDescription}
			</span>
		{/if}
	</div>
	{#if links && links.length > 0}
		<div class="mt-2 flex flex-row flex-wrap items-start gap-2">
			{#each links as link (link.href)}
				<a href={link.href} rel="external">
					<Badge title={link.title} class="flex gap-2">
						<link.icon class="h-4 w-4 " strokeWidth={1.6} />
						{link.title}
					</Badge>
				</a>
			{/each}
		</div>
	{/if}
</li>
