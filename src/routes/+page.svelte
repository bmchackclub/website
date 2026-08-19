<section class="hero relative flex min-h-[90vh] items-center overflow-hidden px-4 py-12">
	<div class="pointer-events-none absolute -right-24 -top-24 h-72 w-72 animate-pulse rounded-full bg-primary/20 blur-3xl"></div>
	<div class="pointer-events-none absolute -bottom-24 left-10 h-64 w-64 animate-pulse rounded-full bg-accent/20 blur-3xl" style="animation-delay: 1s;"></div>
	<div class="pointer-events-none absolute right-1/4 top-1/3 h-48 w-48 animate-pulse rounded-full bg-primary/10 blur-2xl" style="animation-delay: 2s;"></div>

	<div class="absolute inset-0 opacity-[0.02]" style="background-image: linear-gradient(rgba(255,255,255,0.05) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.05) 1px, transparent 1px); background-size: 50px 50px;"></div>

	<div class="relative z-10 mx-auto grid w-full max-w-7xl items-center gap-10 lg:grid-cols-2">
		<div class="flex flex-col gap-7 text-left">
			<div class="text-text animate-slide-up">
				<h1 class="text-3xl font-bold leading-tight tracking-tight sm:text-4xl md:text-5xl">
					Hack Club at <span class="text-primary">British Model College</span>
				</h1>
			</div>

			<div class="animate-slide-up flex flex-col gap-5" style="animation-delay: 0.1s;">
				<p class="max-w-2xl text-base leading-relaxed text-text sm:text-lg md:text-xl">
					<span class="font-bold text-accent">BMC Hack Club</span> is a coding club that does a bit of everything, with one shared mission: learn, teach, and help each other grow. If you are completely new to coding and want to start, there is a place for you here.
				</p>
				<p class="max-w-2xl text-base leading-relaxed text-text sm:text-lg md:text-xl">
					We are part of the global Hack Club network of high school computer science clubs. We usually meet for one hour each week in the computer lab, where you can build your own projects, collaborate with others, join workshops, and participate in events with rewards.
				</p>
			</div>

			<div class="animate-slide-up flex flex-wrap items-center gap-4 pt-2" style="animation-delay: 0.2s;">
				<a
					href="/about"
					class="rounded-full bg-primary px-8 py-3.5 text-sm font-bold text-white transition-all duration-300 hover:scale-105 hover:bg-primary/90 hover:shadow-lg hover:shadow-primary/50"
				>
					About the Club
				</a>
				<a
					href="/contact"
					class="group relative overflow-hidden rounded-full border-2 border-primary/60 px-8 py-3.5 text-sm font-bold text-text backdrop-blur-sm transition-all duration-300 hover:scale-105 hover:border-primary hover:bg-primary/10 hover:shadow-lg hover:shadow-primary/30"
				>
					<span class="relative z-10">Contact Us</span>
				</a>
			</div>
		</div>

		<div class="animate-slide-up relative" style="animation-delay: 0.25s;">
			<div class="absolute -inset-3 rounded-3xl bg-primary/20 blur-2xl"></div>
			<img
				src="/images/bmc.jpg"
				alt="British Model College"
				class="relative h-full max-h-[500px] w-full rounded-3xl border border-white/10 object-cover shadow-2xl"
			/>
		</div>
	</div>
</section>

<style>
	@keyframes slide-up {
		from {
			opacity: 0;
			transform: translateY(30px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	.animate-slide-up {
		animation: slide-up 0.8s ease-out forwards;
		opacity: 0;
	}

	:global(html) {
		scroll-behavior: smooth;
	}
</style>
