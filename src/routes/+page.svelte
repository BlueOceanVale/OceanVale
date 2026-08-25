<script lang="ts">
	import './layout.css';
</script>

<main class="min-h-screen bg-white">
	<section class="flex w-full flex-row items-center justify-between">
		<a href="/" class="mt-2 ml-8 text-lg">Ocean</a>

		<div class="mt-2 mr-4 flex gap-4 text-lg">
			<a href="#projects"> Work </a>
			<a href="#about"> About </a>
			<a href="https://github.com/BlueOceanVale"> Github </a>
		</div>
	</section>

	<section id="hero" class="px-8 py-20">
		<h1 class="mb-5 text-5xl font-bold text-blue-900">Hey, I'm Ocean</h1>

		<p class="mb-5 max-w-xl text-lg text-slate-600">
			I build software, turn ideas into things people use, and learn as I go.
		</p>

		<p class="mb-10 max-w-xl text-lg text-slate-600">
			Currently: Rust · Svelte · TypeScript · PostgreSQL · Tauri
		</p>

		<div class="flex gap-3">
			<a
				class="rounded-xl border border-slate-200 bg-white px-4 py-2 no-underline shadow-sm"
				href="#projects"
			>
				View my work
			</a>

			<a
				class="rounded-xl bg-cyan-600 px-4 py-2 text-white no-underline"
				href="https://github.com/BlueOceanVale"
			>
				GitHub
			</a>
		</div>
	</section>

	<section id="projects">
		<h2 class="mb-8 ml-8 text-3xl font-bold text-blue-900">Selected Work</h2>

		<div class="grid gap-5 px-8 md:grid-cols-3">
			<div class="rounded-2xl border border-blue-100 bg-blue-50 p-6">
				<h3 class="mb-2 text-xl font-semibold text-blue-900">Stratum</h3>
				<p class="text-sm text-slate-600">
					A collaboration platform for workspaces, projects, tasks and teams.
				</p>
				<p class="mb-10 text-sm text-slate-600">Rust · Svelte · Axum · PostgreSQL</p>
				<a href="https://stratum-io.vercel.app" class="text-semibold no-underline">Live Demo ·</a>
				<a href="https://github.com/BlueOceanVale/Stratum" class="text-semibold no-underline">
					Github Repo</a
				>
			</div>

			<div class="rounded-2xl border border-cyan-100 bg-cyan-50 p-6">
				<div class="mb-2 flex flex-row gap-2">
					<h3 class="text-xl font-semibold text-cyan-900">CoachOS</h3>
					<p class="text-sm text-slate-600">(A collaborated project)</p>
				</div>
				<p class="text-sm text-slate-600">A platform for students and teachers. In Development</p>
				<p class="mb-10 text-sm text-slate-600">My Stack: Rust · Axum · PostgreSQL</p>

				<a href="https://github.com/acemaster-gh/tution-coachos" class="text-semibold no-underline"
					>GitHub Repo</a
				>
			</div>

			<div class="rounded-2xl border border-green-100 bg-green-50 p-6">
				<h3 class="mb-2 text-xl font-semibold text-green-900">AeroZap</h3>
				<p class="text-sm text-slate-600">
					A privacy-focused media and metadata cleaning app. In Development
				</p>
			</div>
		</div>
	</section>

	<section id="about"></section>
</main>
