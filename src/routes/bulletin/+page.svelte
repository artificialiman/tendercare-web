<script lang="ts">
	import { base } from '$app/paths';
	import Nav from '$lib/components/Nav.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import { animateOnScroll } from '$lib/actions/scrollFx';
	import bulletin from '$lib/data/bulletin.json';

	// Notices come from src/lib/data/bulletin.json, which the admin app's
	// Bulletin page writes. Built into the page: no database, no fetch.
	interface Post {
		id: string;
		date: string;
		title: string;
		body: string;
		image?: string;
		image_alt?: string;
	}
	const posts = [...(bulletin.posts as Post[])].sort((a, b) => b.date.localeCompare(a.date));

	function longDate(iso: string) {
		const d = new Date(`${iso}T12:00:00Z`);
		return d.toLocaleDateString('en-GB', { day: 'numeric', month: 'long', year: 'numeric', timeZone: 'UTC' });
	}
</script>

<svelte:head>
	<title>Bulletin — Tendercare Comprehensive College</title>
	<meta name="description" content="Tendercare Comprehensive College — notices from the school office." />
</svelte:head>

<Nav current="bulletin" transparent={false} />

<section class="section" style="padding-top:calc(var(--space-20) + var(--space-10));background:var(--color-cream);">
	<div class="container container--md">
		<span use:animateOnScroll class="t-eyebrow" data-animate="fade-up">Bulletin</span>
		<h1 use:animateOnScroll class="t-prestige" style="margin-bottom:var(--space-4);" data-animate="fade-up">
			Notices from<br><em>the school office.</em>
		</h1>
	</div>
</section>

<section class="section" style="background:var(--color-cream);border-top:1px solid var(--color-cream-deep);">
	<div class="container container--md">
		{#if posts.length === 0}
			<p class="t-body" style="opacity:0.55;">No notices yet.</p>
		{/if}
		{#each posts as post (post.id)}
			<article use:animateOnScroll class="notice" id={post.id} data-animate="fade-up">
				<time class="notice__date" datetime={post.date}>{longDate(post.date)}</time>
				<h2 class="notice__title">{post.title}</h2>
				{#if post.image}
					<img class="notice__img" src="{base}{post.image}" alt={post.image_alt ?? post.title} loading="lazy" decoding="async" />
				{/if}
				{#each post.body.split(/\n{2,}/) as para, i (i)}
					<p class="t-body notice__para">{para}</p>
				{/each}
			</article>
		{/each}
	</div>
</section>

<Footer />

<style>
	.notice {
		padding: var(--space-8) 0;
		border-bottom: 1px solid var(--color-cream-deep);
	}
	.notice__date {
		font-family: var(--font-sans);
		font-size: var(--text-xs);
		letter-spacing: var(--tracking-widest);
		text-transform: uppercase;
		opacity: 0.55;
	}
	.notice__title {
		font-family: var(--font-serif);
		font-size: var(--text-2xl);
		font-weight: 400;
		color: var(--color-ink);
		margin: var(--space-2) 0 var(--space-4);
	}
	.notice__img {
		width: 100%;
		max-height: 70vh;
		object-fit: contain;
		border-radius: var(--radius-md);
		margin-bottom: var(--space-4);
		background: var(--color-cream-deep);
	}
	.notice__para {
		white-space: pre-line;
		margin-bottom: var(--space-3);
	}
</style>
