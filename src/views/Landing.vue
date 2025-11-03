<template>
	<div class="landing-page">
		<!-- Animated Background -->
		<div class="animated-bg">
			<div class="gradient-orb orb-1"></div>
			<div class="gradient-orb orb-2"></div>
			<div class="gradient-orb orb-3"></div>
		</div>

		<!-- Hero Section -->
		<section class="hero-section">
			<div class="container">
				<div class="hero-content">
					<transition name="fade-up" appear>
						<div class="hero-badge" v-show="mounted">
							<span class="badge-icon">🚀</span>
							<span>Explore Any WordPress Site</span>
						</div>
					</transition>

					<transition name="fade-up" appear>
						<h1 class="hero-title" v-show="mounted">
							<span class="gradient-text">WordPress API</span>
							<br>
							Explorer
						</h1>
					</transition>

					<transition name="fade-up" appear>
						<p class="hero-description" v-show="mounted">
							Discover, explore, and analyze any WordPress site's REST API.
							<br>
							View posts, pages, media, and custom post types instantly.
						</p>
					</transition>

					<transition name="fade-up" appear>
						<div class="hero-cta" v-show="mounted">
							<button class="btn-primary" @click="scrollToDemo">
								<span>Start Exploring</span>
								<svg width="20" height="20" viewBox="0 0 20 20" fill="none">
									<path d="M7 10L13 10M13 10L10 7M13 10L10 13" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
								</svg>
							</button>
							<a href="https://github.com/AndreiIgna/wp-api-explorer" target="_blank" class="btn-secondary">
								<svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor">
									<path d="M10 0C4.477 0 0 4.477 0 10c0 4.42 2.865 8.17 6.839 9.49.5.092.682-.217.682-.482 0-.237-.008-.866-.013-1.7-2.782.603-3.369-1.34-3.369-1.34-.454-1.156-1.11-1.464-1.11-1.464-.908-.62.069-.608.069-.608 1.003.07 1.531 1.03 1.531 1.03.892 1.529 2.341 1.087 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.11-4.555-4.943 0-1.091.39-1.984 1.029-2.683-.103-.253-.446-1.27.098-2.647 0 0 .84-.269 2.75 1.025A9.578 9.578 0 0110 4.836c.85.004 1.705.114 2.504.336 1.909-1.294 2.747-1.025 2.747-1.025.546 1.377.203 2.394.1 2.647.64.699 1.028 1.592 1.028 2.683 0 3.842-2.339 4.687-4.566 4.935.359.309.678.919.678 1.852 0 1.336-.012 2.415-.012 2.743 0 .267.18.578.688.48C17.137 18.165 20 14.418 20 10c0-5.523-4.477-10-10-10z"/>
								</svg>
								<span>View on GitHub</span>
							</a>
						</div>
					</transition>
				</div>

				<!-- Floating Cards Animation -->
				<div class="hero-visual">
					<div
						v-for="(card, index) in floatingCards"
						:key="index"
						class="floating-card"
						:style="{
							'--delay': card.delay,
							'--duration': card.duration,
							'--x': card.x,
							'--y': card.y
						}"
					>
						<div class="card-content">
							<div class="card-icon">{{ card.icon }}</div>
							<div class="card-label">{{ card.label }}</div>
						</div>
					</div>
				</div>
			</div>
		</section>

		<!-- Features Section -->
		<section class="features-section">
			<div class="container">
				<transition name="fade-up" appear>
					<div class="section-header" v-show="mounted">
						<h2 class="section-title">
							<span class="gradient-text">Powerful Features</span>
						</h2>
						<p class="section-description">
							Everything you need to explore WordPress REST APIs
						</p>
					</div>
				</transition>

				<div class="features-grid">
					<div
						v-for="(feature, index) in features"
						:key="index"
						class="feature-card"
						:class="{'is-visible': visibleFeatures.includes(index)}"
						:style="{'--index': index}"
						ref="featureCards"
					>
						<div class="feature-icon-wrapper">
							<div class="feature-icon">{{ feature.icon }}</div>
						</div>
						<h3 class="feature-title">{{ feature.title }}</h3>
						<p class="feature-description">{{ feature.description }}</p>
					</div>
				</div>
			</div>
		</section>

		<!-- Interactive Demo Section -->
		<section class="demo-section" ref="demoSection">
			<div class="container">
				<div class="demo-content">
					<div class="demo-text">
						<transition name="fade-up">
							<div v-show="demoVisible">
								<h2 class="demo-title">Try It Now</h2>
								<p class="demo-description">
									Enter any WordPress site URL and instantly explore its content structure,
									posts, media, and custom post types through the REST API.
								</p>
								<ul class="demo-features">
									<li>
										<svg width="20" height="20" viewBox="0 0 20 20" fill="none">
											<path d="M7 10L9 12L13 8M19 10C19 14.9706 14.9706 19 10 19C5.02944 19 1 14.9706 1 10C1 5.02944 5.02944 1 10 1C14.9706 1 19 5.02944 19 10Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
										</svg>
										<span>Real-time API exploration</span>
									</li>
									<li>
										<svg width="20" height="20" viewBox="0 0 20 20" fill="none">
											<path d="M7 10L9 12L13 8M19 10C19 14.9706 14.9706 19 10 19C5.02944 19 1 14.9706 1 10C1 5.02944 5.02944 1 10 1C14.9706 1 19 5.02944 19 10Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
										</svg>
										<span>Browse posts, pages, and media</span>
									</li>
									<li>
										<svg width="20" height="20" viewBox="0 0 20 20" fill="none">
											<path d="M7 10L9 12L13 8M19 10C19 14.9706 14.9706 19 10 19C5.02944 19 1 14.9706 1 10C1 5.02944 5.02944 1 10 1C14.9706 1 19 5.02944 19 10Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
										</svg>
										<span>Proxy support for CORS</span>
									</li>
								</ul>
							</div>
						</transition>
					</div>

					<div class="demo-input-wrapper">
						<transition name="scale-in">
							<div class="demo-input-card" v-show="demoVisible">
								<div class="input-group">
									<div class="input-icon">🌐</div>
									<input
										type="url"
										v-model="demoUrl"
										placeholder="https://wordpress.org"
										class="demo-input"
										@keyup.enter="startExploring"
									>
								</div>
								<button class="btn-explore" @click="startExploring">
									<span>Explore Now</span>
									<div class="btn-glow"></div>
								</button>

								<div class="demo-examples">
									<span class="examples-label">Try:</span>
									<button
										v-for="example in exampleSites"
										:key="example"
										@click="demoUrl = example"
										class="example-btn"
									>
										{{ example }}
									</button>
								</div>
							</div>
						</transition>
					</div>
				</div>
			</div>
		</section>

		<!-- Stats Section -->
		<section class="stats-section">
			<div class="container">
				<div class="stats-grid">
					<div
						v-for="(stat, index) in stats"
						:key="index"
						class="stat-card"
						:class="{'is-visible': statsVisible}"
					>
						<div class="stat-number">
							<span v-if="statsVisible">{{ animateNumber(stat.value, index) }}</span>
							<span v-else>0</span>
							<span>{{ stat.suffix }}</span>
						</div>
						<div class="stat-label">{{ stat.label }}</div>
					</div>
				</div>
			</div>
		</section>

		<!-- CTA Section -->
		<section class="cta-section">
			<div class="container">
				<div class="cta-card">
					<h2 class="cta-title">Ready to Explore?</h2>
					<p class="cta-description">
						Start discovering WordPress sites in a whole new way
					</p>
					<button class="btn-cta" @click="startExploring">
						<span>Get Started Free</span>
						<div class="btn-shine"></div>
					</button>
				</div>
			</div>
		</section>
	</div>
</template>

<script>
export default {
	name: 'Landing',
	data() {
		return {
			mounted: false,
			demoUrl: '',
			demoVisible: false,
			statsVisible: false,
			visibleFeatures: [],
			animatedNumbers: {},
			exampleSites: ['wordpress.org', 'ma.tt', 'techcrunch.com'],
			floatingCards: [
				{ icon: '📝', label: 'Posts', delay: '0s', duration: '3s', x: '20%', y: '10%' },
				{ icon: '📄', label: 'Pages', delay: '0.5s', duration: '3.5s', x: '70%', y: '15%' },
				{ icon: '🖼️', label: 'Media', delay: '1s', duration: '4s', x: '15%', y: '70%' },
				{ icon: '🔧', label: 'Custom Types', delay: '1.5s', duration: '3.2s', x: '75%', y: '75%' },
			],
			features: [
				{
					icon: '⚡',
					title: 'Lightning Fast',
					description: 'Instantly load and explore WordPress REST API endpoints with optimized performance.'
				},
				{
					icon: '🔍',
					title: 'Deep Exploration',
					description: 'Browse posts, pages, media, custom post types, taxonomies and more.'
				},
				{
					icon: '🎨',
					title: 'Beautiful UI',
					description: 'Clean, modern interface that makes API exploration intuitive and enjoyable.'
				},
				{
					icon: '🔐',
					title: 'CORS Proxy',
					description: 'Built-in proxy support to bypass CORS restrictions when needed.'
				},
				{
					icon: '📱',
					title: 'Responsive',
					description: 'Works perfectly on desktop, tablet, and mobile devices.'
				},
				{
					icon: '🌐',
					title: 'Open Source',
					description: 'Free and open source. Contribute or customize for your needs.'
				}
			],
			stats: [
				{ value: 1000, suffix: '+', label: 'Sites Explored' },
				{ value: 50, suffix: 'K+', label: 'API Calls' },
				{ value: 100, suffix: '%', label: 'Open Source' },
			]
		}
	},
	mounted() {
		this.mounted = true
		this.setupScrollObserver()
	},
	beforeDestroy() {
		if (this.observer) {
			this.observer.disconnect()
		}
	},
	methods: {
		scrollToDemo() {
			this.$refs.demoSection.scrollIntoView({ behavior: 'smooth' })
		},
		startExploring() {
			if (this.demoUrl) {
				let url = this.demoUrl
				if (!url.startsWith('http://') && !url.startsWith('https://')) {
					url = `https://${url}`
				}
				try {
					const urlObj = new URL(url)
					this.$router.push({ name: 'Home', params: { host: urlObj.host } })
				} catch (error) {
					alert('Please enter a valid URL')
				}
			}
		},
		setupScrollObserver() {
			this.observer = new IntersectionObserver(
				(entries) => {
					entries.forEach(entry => {
						if (entry.target === this.$refs.demoSection && entry.isIntersecting) {
							this.demoVisible = true
						}

						if (entry.target.classList.contains('stats-section') && entry.isIntersecting) {
							this.statsVisible = true
						}

						if (entry.target.classList.contains('feature-card') && entry.isIntersecting) {
							const index = Array.from(this.$refs.featureCards).indexOf(entry.target)
							if (!this.visibleFeatures.includes(index)) {
								this.visibleFeatures.push(index)
							}
						}
					})
				},
				{ threshold: 0.2 }
			)

			if (this.$refs.demoSection) {
				this.observer.observe(this.$refs.demoSection)
			}

			const statsSection = document.querySelector('.stats-section')
			if (statsSection) {
				this.observer.observe(statsSection)
			}

			if (this.$refs.featureCards) {
				this.$refs.featureCards.forEach(card => {
					this.observer.observe(card)
				})
			}
		},
		animateNumber(target, index) {
			if (!this.animatedNumbers[index]) {
				this.animatedNumbers[index] = 0
				const duration = 2000
				const steps = 60
				const increment = target / steps
				const interval = duration / steps

				const timer = setInterval(() => {
					this.animatedNumbers[index] += increment
					if (this.animatedNumbers[index] >= target) {
						this.animatedNumbers[index] = target
						clearInterval(timer)
					}
					this.$forceUpdate()
				}, interval)
			}
			return Math.floor(this.animatedNumbers[index])
		}
	}
}
</script>

<style scoped lang="scss">
.landing-page {
	min-height: 100vh;
	background: #0a0a0f;
	color: #fff;
	overflow-x: hidden;
	position: relative;
}

/* Animated Background */
.animated-bg {
	position: fixed;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	z-index: 0;
	overflow: hidden;
	pointer-events: none;
}

.gradient-orb {
	position: absolute;
	border-radius: 50%;
	filter: blur(80px);
	opacity: 0.3;
	animation: float 20s infinite ease-in-out;
}

.orb-1 {
	width: 500px;
	height: 500px;
	background: linear-gradient(45deg, #6366f1, #8b5cf6);
	top: -200px;
	left: -200px;
	animation-delay: 0s;
}

.orb-2 {
	width: 400px;
	height: 400px;
	background: linear-gradient(45deg, #ec4899, #f43f5e);
	top: 50%;
	right: -200px;
	animation-delay: 5s;
}

.orb-3 {
	width: 450px;
	height: 450px;
	background: linear-gradient(45deg, #3b82f6, #06b6d4);
	bottom: -200px;
	left: 50%;
	animation-delay: 10s;
}

@keyframes float {
	0%, 100% {
		transform: translate(0, 0) scale(1);
	}
	33% {
		transform: translate(50px, -50px) scale(1.1);
	}
	66% {
		transform: translate(-50px, 50px) scale(0.9);
	}
}

/* Container */
.container {
	max-width: 1200px;
	margin: 0 auto;
	padding: 0 2rem;
	position: relative;
	z-index: 1;
}

/* Hero Section */
.hero-section {
	min-height: 100vh;
	display: flex;
	align-items: center;
	justify-content: center;
	position: relative;
	padding: 4rem 0;
}

.hero-content {
	text-align: center;
	max-width: 800px;
	margin: 0 auto;
}

.hero-badge {
	display: inline-flex;
	align-items: center;
	gap: 0.5rem;
	padding: 0.5rem 1.5rem;
	background: rgba(255, 255, 255, 0.05);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 50px;
	margin-bottom: 2rem;
	backdrop-filter: blur(10px);
	transition: all 0.3s;

	&:hover {
		background: rgba(255, 255, 255, 0.1);
		border-color: rgba(255, 255, 255, 0.2);
	}

	.badge-icon {
		font-size: 1.2rem;
	}
}

.hero-title {
	font-size: 4.5rem;
	font-weight: 800;
	line-height: 1.1;
	margin-bottom: 1.5rem;
	letter-spacing: -0.02em;

	@media (max-width: 768px) {
		font-size: 3rem;
	}
}

.gradient-text {
	background: linear-gradient(135deg, #6366f1 0%, #ec4899 50%, #f43f5e 100%);
	-webkit-background-clip: text;
	-webkit-text-fill-color: transparent;
	background-clip: text;
	animation: gradient-shift 5s ease infinite;
	background-size: 200% 200%;
}

@keyframes gradient-shift {
	0%, 100% {
		background-position: 0% 50%;
	}
	50% {
		background-position: 100% 50%;
	}
}

.hero-description {
	font-size: 1.25rem;
	color: rgba(255, 255, 255, 0.7);
	margin-bottom: 2.5rem;
	line-height: 1.6;
}

.hero-cta {
	display: flex;
	gap: 1rem;
	justify-content: center;
	align-items: center;
	flex-wrap: wrap;
}

.btn-primary {
	display: inline-flex;
	align-items: center;
	gap: 0.5rem;
	padding: 1rem 2rem;
	background: linear-gradient(135deg, #6366f1, #8b5cf6);
	border: none;
	border-radius: 12px;
	color: white;
	font-size: 1.1rem;
	font-weight: 600;
	cursor: pointer;
	transition: all 0.3s;
	box-shadow: 0 10px 30px rgba(99, 102, 241, 0.3);

	&:hover {
		transform: translateY(-2px);
		box-shadow: 0 15px 40px rgba(99, 102, 241, 0.4);
	}
}

.btn-secondary {
	display: inline-flex;
	align-items: center;
	gap: 0.5rem;
	padding: 1rem 2rem;
	background: rgba(255, 255, 255, 0.05);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 12px;
	color: white;
	font-size: 1.1rem;
	font-weight: 600;
	text-decoration: none;
	cursor: pointer;
	transition: all 0.3s;
	backdrop-filter: blur(10px);

	&:hover {
		background: rgba(255, 255, 255, 0.1);
		border-color: rgba(255, 255, 255, 0.2);
		transform: translateY(-2px);
	}
}

/* Floating Cards */
.hero-visual {
	position: absolute;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	pointer-events: none;
	opacity: 0.6;
}

.floating-card {
	position: absolute;
	animation: cardFloat var(--duration) infinite ease-in-out;
	animation-delay: var(--delay);
	left: var(--x);
	top: var(--y);
}

.card-content {
	background: rgba(255, 255, 255, 0.05);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 12px;
	padding: 1rem 1.5rem;
	backdrop-filter: blur(10px);
	display: flex;
	align-items: center;
	gap: 0.75rem;
}

.card-icon {
	font-size: 1.5rem;
}

.card-label {
	font-size: 0.9rem;
	font-weight: 500;
}

@keyframes cardFloat {
	0%, 100% {
		transform: translateY(0) rotate(0deg);
	}
	50% {
		transform: translateY(-20px) rotate(2deg);
	}
}

/* Features Section */
.features-section {
	padding: 8rem 0;
	position: relative;
}

.section-header {
	text-align: center;
	margin-bottom: 4rem;
}

.section-title {
	font-size: 3rem;
	font-weight: 800;
	margin-bottom: 1rem;

	@media (max-width: 768px) {
		font-size: 2rem;
	}
}

.section-description {
	font-size: 1.25rem;
	color: rgba(255, 255, 255, 0.7);
}

.features-grid {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
	gap: 2rem;
}

.feature-card {
	background: rgba(255, 255, 255, 0.03);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 20px;
	padding: 2.5rem;
	transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
	opacity: 0;
	transform: translateY(30px);
	backdrop-filter: blur(10px);

	&.is-visible {
		opacity: 1;
		transform: translateY(0);
		transition-delay: calc(var(--index) * 0.1s);
	}

	&:hover {
		background: rgba(255, 255, 255, 0.05);
		border-color: rgba(99, 102, 241, 0.5);
		transform: translateY(-5px);
		box-shadow: 0 20px 40px rgba(99, 102, 241, 0.2);
	}
}

.feature-icon-wrapper {
	width: 60px;
	height: 60px;
	background: linear-gradient(135deg, #6366f1, #8b5cf6);
	border-radius: 15px;
	display: flex;
	align-items: center;
	justify-content: center;
	margin-bottom: 1.5rem;
}

.feature-icon {
	font-size: 2rem;
}

.feature-title {
	font-size: 1.5rem;
	font-weight: 700;
	margin-bottom: 0.75rem;
}

.feature-description {
	color: rgba(255, 255, 255, 0.7);
	line-height: 1.6;
}

/* Demo Section */
.demo-section {
	padding: 8rem 0;
	position: relative;
}

.demo-content {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: 4rem;
	align-items: center;

	@media (max-width: 968px) {
		grid-template-columns: 1fr;
		gap: 3rem;
	}
}

.demo-title {
	font-size: 3rem;
	font-weight: 800;
	margin-bottom: 1.5rem;
	background: linear-gradient(135deg, #6366f1, #ec4899);
	-webkit-background-clip: text;
	-webkit-text-fill-color: transparent;
	background-clip: text;
}

.demo-description {
	font-size: 1.125rem;
	color: rgba(255, 255, 255, 0.7);
	line-height: 1.6;
	margin-bottom: 2rem;
}

.demo-features {
	list-style: none;
	padding: 0;
	margin: 0;

	li {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		margin-bottom: 1rem;
		color: rgba(255, 255, 255, 0.9);

		svg {
			stroke: #6366f1;
			flex-shrink: 0;
		}
	}
}

.demo-input-card {
	background: rgba(255, 255, 255, 0.03);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 24px;
	padding: 3rem;
	backdrop-filter: blur(10px);
}

.input-group {
	display: flex;
	align-items: center;
	gap: 1rem;
	background: rgba(255, 255, 255, 0.05);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 16px;
	padding: 0.75rem 1.5rem;
	margin-bottom: 1.5rem;
	transition: all 0.3s;

	&:focus-within {
		border-color: #6366f1;
		box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
	}
}

.input-icon {
	font-size: 1.5rem;
}

.demo-input {
	flex: 1;
	background: none;
	border: none;
	color: white;
	font-size: 1.125rem;
	outline: none;

	&::placeholder {
		color: rgba(255, 255, 255, 0.4);
	}
}

.btn-explore {
	width: 100%;
	padding: 1.25rem 2rem;
	background: linear-gradient(135deg, #6366f1, #8b5cf6);
	border: none;
	border-radius: 12px;
	color: white;
	font-size: 1.125rem;
	font-weight: 600;
	cursor: pointer;
	position: relative;
	overflow: hidden;
	transition: all 0.3s;
	margin-bottom: 1.5rem;

	&:hover {
		transform: translateY(-2px);
		box-shadow: 0 15px 40px rgba(99, 102, 241, 0.4);
	}
}

.btn-glow {
	position: absolute;
	top: 0;
	left: -100%;
	width: 100%;
	height: 100%;
	background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
	animation: buttonGlow 3s infinite;
}

@keyframes buttonGlow {
	0% {
		left: -100%;
	}
	100% {
		left: 100%;
	}
}

.demo-examples {
	display: flex;
	flex-wrap: wrap;
	gap: 0.5rem;
	align-items: center;
}

.examples-label {
	color: rgba(255, 255, 255, 0.5);
	font-size: 0.875rem;
}

.example-btn {
	padding: 0.5rem 1rem;
	background: rgba(255, 255, 255, 0.05);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 8px;
	color: rgba(255, 255, 255, 0.8);
	font-size: 0.875rem;
	cursor: pointer;
	transition: all 0.3s;

	&:hover {
		background: rgba(255, 255, 255, 0.1);
		border-color: #6366f1;
		color: white;
	}
}

/* Stats Section */
.stats-section {
	padding: 6rem 0;
	position: relative;
}

.stats-grid {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
	gap: 3rem;
}

.stat-card {
	text-align: center;
	padding: 2rem;
	background: rgba(255, 255, 255, 0.03);
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 20px;
	backdrop-filter: blur(10px);
	transition: all 0.5s;
	opacity: 0;
	transform: scale(0.8);

	&.is-visible {
		opacity: 1;
		transform: scale(1);
	}

	&:hover {
		background: rgba(255, 255, 255, 0.05);
		border-color: rgba(99, 102, 241, 0.5);
		transform: scale(1.05);
	}
}

.stat-number {
	font-size: 3.5rem;
	font-weight: 800;
	background: linear-gradient(135deg, #6366f1, #ec4899);
	-webkit-background-clip: text;
	-webkit-text-fill-color: transparent;
	background-clip: text;
	margin-bottom: 0.5rem;
}

.stat-label {
	font-size: 1.125rem;
	color: rgba(255, 255, 255, 0.7);
}

/* CTA Section */
.cta-section {
	padding: 8rem 0;
	position: relative;
}

.cta-card {
	text-align: center;
	padding: 5rem 3rem;
	background: linear-gradient(135deg, rgba(99, 102, 241, 0.1), rgba(236, 72, 153, 0.1));
	border: 1px solid rgba(255, 255, 255, 0.1);
	border-radius: 30px;
	backdrop-filter: blur(10px);
	position: relative;
	overflow: hidden;

	&::before {
		content: '';
		position: absolute;
		top: -50%;
		left: -50%;
		width: 200%;
		height: 200%;
		background: radial-gradient(circle, rgba(99, 102, 241, 0.1) 0%, transparent 70%);
		animation: ctaPulse 4s infinite;
	}
}

@keyframes ctaPulse {
	0%, 100% {
		transform: scale(1);
		opacity: 1;
	}
	50% {
		transform: scale(1.1);
		opacity: 0.8;
	}
}

.cta-title {
	font-size: 3rem;
	font-weight: 800;
	margin-bottom: 1rem;
	position: relative;
	z-index: 1;

	@media (max-width: 768px) {
		font-size: 2rem;
	}
}

.cta-description {
	font-size: 1.25rem;
	color: rgba(255, 255, 255, 0.7);
	margin-bottom: 2.5rem;
	position: relative;
	z-index: 1;
}

.btn-cta {
	padding: 1.25rem 3rem;
	background: linear-gradient(135deg, #6366f1, #8b5cf6);
	border: none;
	border-radius: 12px;
	color: white;
	font-size: 1.25rem;
	font-weight: 700;
	cursor: pointer;
	position: relative;
	overflow: hidden;
	transition: all 0.3s;
	z-index: 1;

	&:hover {
		transform: translateY(-3px);
		box-shadow: 0 20px 50px rgba(99, 102, 241, 0.5);
	}
}

.btn-shine {
	position: absolute;
	top: -50%;
	left: -50%;
	width: 200%;
	height: 200%;
	background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.1), transparent);
	transform: rotate(45deg);
	animation: shine 3s infinite;
}

@keyframes shine {
	0% {
		transform: translateX(-100%) translateY(-100%) rotate(45deg);
	}
	100% {
		transform: translateX(100%) translateY(100%) rotate(45deg);
	}
}

/* Transitions */
.fade-up-enter-active,
.fade-up-leave-active {
	transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-up-enter,
.fade-up-leave-to {
	opacity: 0;
	transform: translateY(30px);
}

.scale-in-enter-active,
.scale-in-leave-active {
	transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.scale-in-enter,
.scale-in-leave-to {
	opacity: 0;
	transform: scale(0.9);
}
</style>
