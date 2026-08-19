<section class="relative overflow-hidden px-4 py-16">
	<div class="pointer-events-none absolute -left-24 top-12 h-72 w-72 rounded-full bg-primary/20 blur-3xl"></div>
	<div class="pointer-events-none absolute bottom-0 right-12 h-64 w-64 rounded-full bg-accent/20 blur-3xl"></div>

	<div class="relative z-10 mx-auto flex w-full max-w-6xl flex-col gap-14">
		<div class="space-y-5">
			<p class="text-sm font-semibold uppercase tracking-[0.2em] text-accent">About BMCHC</p>
			<h1 class="text-3xl font-bold text-text sm:text-4xl md:text-5xl">A Creative Coding Community at British Model College</h1>
			<p class="max-w-3xl text-base leading-relaxed text-secondary sm:text-lg">
				British Model College Hack Club is open to everyone. Whether you are just getting started or already building projects, this club is a shared space to learn, teach, collaborate, and grow through real hands-on work.
			</p>
		</div>

		<div class="grid gap-6 rounded-3xl border border-white/10 bg-gradient-to-br from-elevated/80 to-background/40 p-6 shadow-2xl shadow-black/20 md:grid-cols-2 md:p-8">
			<div class="rounded-2xl border border-white/5 bg-white/5 p-5">
				<h2 class="text-2xl font-bold text-accent">How the Club Works</h2>
				<p class="mt-3 text-sm leading-relaxed text-text sm:text-base">
					We usually meet for around one hour each week, mostly in the computer lab, so bringing your own device is optional. Members can work on personal projects, team up with friends, or join live walkthrough workshops to learn something new together.
				</p>
				<p class="mt-3 text-sm leading-relaxed text-text sm:text-base">
					We also take part in Hack Club events throughout the year and in club workshops that can include rewards like food allowances, stickers, consoles, and gift cards. Rewards and grants are limited to members aged 18 and under.
				</p>
			</div>
			<div class="rounded-2xl border border-white/5 bg-white/5 p-5">
				<h2 class="text-2xl font-bold text-accent">Joining BMCHC</h2>
				<p class="mt-3 text-sm leading-relaxed text-text sm:text-base">
					Everyone is welcome to join, attend workshops, or simply hang out. To become an official member and be eligible for workshop rewards, complete the join form.
				</p>
				<a href="https://bmchc.fillout.com/join" target="_blank" class="mt-5 inline-flex rounded-full bg-primary px-6 py-3 text-sm font-bold text-white transition hover:scale-105 hover:bg-primary/90">
					Fill the Join Form
				</a>
			</div>
		</div>

		<div>
			<h2 class="mb-5 text-2xl font-bold text-text">Current Members</h2>
			<div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
				{#each Array(6) as _, i}
					<div class="group overflow-hidden rounded-2xl border border-white/10 bg-gradient-to-b from-elevated/80 to-background/40 p-4 shadow-lg shadow-black/10 transition duration-300 hover:-translate-y-1 hover:border-primary/40 hover:shadow-primary/10">
						<img
							src={`https://placehold.co/600x400/252429/FFFFFF?text=Member+${i + 1}`}
							alt={`Member placeholder ${i + 1}`}
							class="h-44 w-full rounded-xl object-cover transition duration-300 group-hover:scale-[1.02]"
						/>
						<p class="mt-3 text-sm font-semibold text-text">Member Name</p>
						<p class="text-xs text-secondary">Role / Team</p>
					</div>
				{/each}
			</div>
		</div>

		<div>
			<h2 class="mb-5 text-2xl font-bold text-text">Past Members</h2>
			<div class="grid gap-6 md:grid-cols-3">
				<article class="rounded-2xl border border-white/10 bg-gradient-to-br from-elevated/90 to-background/40 p-5 shadow-xl shadow-black/15 backdrop-blur-sm">
					<img src="https://placehold.co/600x400/252429/FFFFFF?text=Crystal+Bajgai" alt="Portrait of Crystal Bajgai (placeholder)" class="h-44 w-full rounded-xl object-cover" />
					<h2 class="mt-4 text-xl font-bold text-text">Crystal Bajgai</h2>
					<p class="mt-2 text-sm font-semibold text-primary">Co-founder & President</p>
					<p class="text-sm text-secondary">2025-2026</p>
				</article>
				<article class="rounded-2xl border border-white/10 bg-gradient-to-br from-elevated/90 to-background/40 p-5 shadow-xl shadow-black/15 backdrop-blur-sm">
					<img src="https://placehold.co/600x400/252429/FFFFFF?text=Aryan+Dhungana" alt="Portrait of Aryan Dhungana (placeholder)" class="h-44 w-full rounded-xl object-cover" />
					<h2 class="mt-4 text-xl font-bold text-text">Aryan Dhungana</h2>
					<p class="mt-2 text-sm font-semibold text-primary">Co-founder & Vice President</p>
					<p class="text-sm text-secondary">2025-2026</p>
				</article>
				<article class="rounded-2xl border border-white/10 bg-gradient-to-br from-elevated/90 to-background/40 p-5 shadow-xl shadow-black/15 backdrop-blur-sm">
					<img src="https://placehold.co/600x400/252429/FFFFFF?text=Sifasa+Dhungana" alt="Portrait of Sifasa Dhungana (placeholder)" class="h-44 w-full rounded-xl object-cover" />
					<h2 class="mt-4 text-xl font-bold text-text">Sifasa Dhungana</h2>
					<p class="mt-2 text-sm font-semibold text-primary">Co-founder & Secretary</p>
					<p class="text-sm text-secondary">2025-2026</p>
				</article>
			</div>
			<div class="mt-6 grid gap-4 rounded-2xl border border-white/10 bg-white/5 p-5 sm:grid-cols-2 lg:grid-cols-3">
				<div class="rounded-xl border border-white/10 bg-background/40 px-4 py-3 text-text">Aarav Shrestha</div>
				<div class="rounded-xl border border-white/10 bg-background/40 px-4 py-3 text-text">Nisha Karki</div>
				<div class="rounded-xl border border-white/10 bg-background/40 px-4 py-3 text-text">Sujan Thapa</div>
			</div>
		</div>
	</div>
</section>
