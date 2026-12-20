<script lang="ts">
	import bg from '$lib/assets/newuntitled.webp';
	import {
		LayoutGridCircles,
		FolderGit2,
		BookOpen,
		Terminal,
		Mail,
		Sparkles,
		Compass
	} from '@lucide/svelte';

	const navDeck = [
		{ name: 'Projects', href: '/projects', icon: FolderGit2 },
		{ name: 'Blog', href: '/blog', icon: BookOpen },
		{ name: 'Stack', href: '/stack', icon: Terminal },
		{ name: 'Explore', href: '/explore', icon: Compass },
		{ name: 'Showcase', href: '/showcase', icon: Sparkles },
		{ name: 'Contact', href: '/contact', icon: Mail }
	];
</script>

<main
	class="flex min-h-screen flex-col bg-white bg-cover bg-center selection:bg-[#fed7aa]"
	style="background-image: url('{bg}');"
>
	<!--Nav-->
	<section class="mb-2 flex w-full flex-row items-center justify-between">
		<a href="/" class="mt-2 ml-8 text-lg">Ocean</a>

		<div class="mt-2 mr-4 flex gap-4 text-lg">
			<a href="/">Home</a>
			<a href="/about">About</a>
			<a href="/work">Work</a>
			<LayoutGridCircles class="size-6 items-center" />
		</div>
	</section>
</main>
