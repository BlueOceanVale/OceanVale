<script lang="ts">
	import './layout.css';
	import bg from '$lib/assets/newuntitled.webp';
</script>

<main class="min-h-screen bg-white" style="background-image: url('{bg}');">
	<!--Nav-->
	<section class="mb-2 flex w-full flex-row items-center justify-between">
		<a href="/" class="mt-2 ml-8 text-lg">Ocean</a>

		<div class="mt-2 mr-4 flex gap-4 text-lg">
			<a href="#work">Work</a>
			<a href="#about">About</a>
			<a href="https://github.com/BlueOceanVale">Github</a>
		</div>
	</section>

	<hr class="border-b border-slate-200 shadow-[2px_0px_5px_rgba(0,0,0,0.08)]" />
	<!--Hero-->
	<section id="hero" class="flex min-h-screen -translate-y-24 flex-col items-center justify-center">
		<h1 class="mb-5 text-9xl font-bold tracking-tight text-blue-900">Hey, I'm Ocean</h1>

		<!--<p class="mb-5 max-w-xl text-lg text-slate-600">
			I build software, turn ideas into things people use, and learn as I go.
		</p>

		<p class="mb-10 max-w-xl text-lg text-slate-600">
			Currently: Rust · Svelte · TypeScript · Axum · React · Python
		</p> -->

		<div class="mt-10 flex gap-3">
			<a
				class="rounded-xl border border-slate-200 bg-white px-4 py-2 no-underline shadow-[2px_2px_4px_rgba(0,0,0,0.08)] hover:scale-103"
				href="#work"
			>
				View my work
			</a>

			<a
				class="rounded-xl bg-cyan-600 px-4 py-2 text-white no-underline hover:scale-103"
				href="https://github.com/BlueOceanVale"
			>
				GitHub
			</a>
		</div>
	</section>

	<!--Projects-->
	<section id="work">
		<h2 class="mb-8 ml-8 text-3xl font-bold text-blue-900">My Projects</h2>

		<div class="grid gap-5 px-8 md:grid-cols-3">
			<!-- Stratum -->
			<div class="rounded-2xl border border-blue-100 bg-blue-50 p-6">
				<h3 class="mb-2 text-xl font-semibold text-blue-900">Stratum</h3>

				<p class="mb-4 text-sm text-slate-600">
					A collaboration platform for workspaces, projects, tasks, and teams.
				</p>

				<p class="mb-6 text-sm text-slate-500">Rust · Svelte · Axum · PostgreSQL</p>

				<div class="flex gap-4">
					<a href="https://stratum-io.vercel.app" class="font-semibold text-blue-900 no-underline">
						Live Demo
					</a>

					<p>|</p>

					<a
						href="https://github.com/BlueOceanVale/Stratum"
						class="font-semibold text-blue-900 no-underline"
					>
						GitHub
					</a>
				</div>
			</div>

			<!-- CoachOS -->
			<div class="rounded-2xl border border-cyan-100 bg-cyan-50 p-6">
				<div class="mb-2 flex flex-wrap items-baseline gap-2">
					<h3 class="text-xl font-semibold text-cyan-900">CoachOS</h3>
					<span class="text-sm text-slate-500">Collaborative project</span>
				</div>

				<p class="mb-4 text-sm text-slate-600">
					A platform for students and teachers, currently in development.
				</p>

				<p class="mb-6 text-sm text-slate-500">Rust · Axum · PostgreSQL</p>

				<a
					href="https://github.com/acemaster-gh/tution-coachos"
					class="font-semibold text-cyan-900 no-underline"
				>
					GitHub
				</a>
			</div>

			<!-- AeroZap -->
			<div class="rounded-2xl border border-green-100 bg-green-50 p-6">
				<h3 class="mb-2 text-xl font-semibold text-green-900">AeroZap</h3>

				<p class="mb-4 text-sm text-slate-600">
					A privacy-focused app for cleaning media files and removing metadata.
				</p>

				<p class="mb-6 text-sm text-slate-500">Rust · Tauri</p>

				<span class="text-sm font-semibold text-green-900"> In Development </span>
			</div>
		</div>
	</section>

	<!--About-->
	<section class="mt-16 ml-8 max-w-2xl" id="about">
		<h2 class="mb-8 text-3xl font-bold text-blue-900">About</h2>

		<p class="mb-3 font-semibold">Hey there, I'm Ocean, a developer from Hyderabad.</p>

		<p class="mb-5">
			I love building products that people use, tinkering with software, and exploring my other
			hobbies.
		</p>

		<p>
			<strong>I work with:</strong> Rust · Svelte · TypeScript · PostgreSQL · Tauri
		</p>
		<p><strong>Projects:</strong> Stratum · CoachOS · Barrel · AeroZap</p>
		<p>
			<strong>Email:</strong>
			<a href="mailto:bluecloudyriver@gmail.com">bluecloudyriver@gmail.com</a>
		</p>
	</section>
</main>
