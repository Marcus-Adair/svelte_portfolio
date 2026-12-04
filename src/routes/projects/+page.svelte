<script lang="ts">
	import odfDashPic from '$lib/assets/ODF_dash_pic_2.png';
	import elm2048pic from '$lib/assets/ELM_2048_pic.png';
	import fqsPaperPic from '$lib/assets/ODF_git_paper_2.png';
	import sedePic from '$lib/assets/SEDE_screenshot.png';
	import alpsPic from '$lib/assets/alps_git_repo_screenshot.png';
	import portfolioPicV3 from '$lib/assets/portfolio_pic_v3.png';
	import portfolioPicV3Dark from '$lib/assets/portfolio_pic_v3_dark.png';
	import svelte2048pic from '$lib/assets/svelte_2048_pic.png';
	import tweakcnClonePic from '$lib/assets/tweakcn_clone_pic.png'
	import easyScrumPic from '$lib/assets/easy-scrum_pic.png';
	import vvsbPic from '$lib/assets/vvsb_website_screenshot.png';
	import starterPic from '$lib/assets/starter_template_svelte_screenshot.png';
	import hyphenatePic from '$lib/assets/hyphenateScreenshot.png';

	import covenantPic from '$lib/assets/covenantHeroPhoto.png';

	import Link from '$lib/components/link.svelte';
	import ProjectCard from './components/projectCard.svelte';
	import gsap from "gsap";
	import AnimatedSeparator from '$lib/components/animatedSeparator.svelte';
	import { onMount } from 'svelte';
	import { PAGE_ENTER_DELAY } from '$lib/consts/style';
	import { mode } from 'mode-watcher';

	let covenantDiv: HTMLDivElement;
	let hyphenateDiv: HTMLDivElement;
	let starterDiv: HTMLDivElement;
	let vvsbDiv: HTMLDivElement;
	let easyScrumDiv: HTMLDivElement;
	let tweakcnCloneDiv: HTMLDivElement;
	let svelte2048Div: HTMLDivElement;
	let portfolioDiv: HTMLDivElement;
	let odfDiv: HTMLDivElement;
	let alpsDiv: HTMLDivElement;
	let elm2048Div: HTMLDivElement;
	let fdwDiv: HTMLDivElement;
	let sedeDiv: HTMLDivElement;
	onMount(() => {
		gsap.fromTo(
			".animate-text-in",
			{ x: -350},
			{ x: 0, duration: 0.26, ease: "power1.out", delay: PAGE_ENTER_DELAY }
		);

		const ANIM = { y: 40, duration:0.2, opacity: 0,  ease: "power1.out" };
		const OVERLAP = "-=0.12";

		// TODO: engineer this better so order is dynamic based on the ProjectCard order
		const tl = gsap.timeline({ delay: PAGE_ENTER_DELAY });
		tl.from(covenantDiv, ANIM);
		tl.from(vvsbDiv, ANIM);
		tl.from(hyphenateDiv, ANIM);
		tl.from(starterDiv, ANIM);
		tl.from(portfolioDiv, ANIM, OVERLAP);
		tl.from(easyScrumDiv, ANIM);
		tl.from(svelte2048Div, ANIM, OVERLAP);
		tl.from(tweakcnCloneDiv, ANIM, OVERLAP);
		tl.from(odfDiv, ANIM, OVERLAP);
		tl.from(alpsDiv, ANIM, OVERLAP);
		tl.from(elm2048Div, ANIM, OVERLAP);
		tl.from(fdwDiv, ANIM, OVERLAP);
		tl.from(sedeDiv, ANIM, OVERLAP);
	});
</script>

<svelte:head>
  <title>Projects • Marcus Adair</title>
</svelte:head>

<div class="flex flex-col gap-6">
		<h1 class="mr-44 text-4xl md:text-5xl animate-text-in font-[Disket-Mono] font-bold">Projects</h1>

		<div class="flex flex-col gap-1.25 mt-2">
			<span class="text-xs text-muted-foreground">NOTABLE PROJECTS</span>
			<AnimatedSeparator />
		</div>

		<div class="grid grid-cols-1 gap-8 lg:grid-cols-2">
			<ProjectCard
				bind:divElt={covenantDiv}
				title='Covenant Website'
				url="https://www.covenant.com/"
				src={covenantPic}
				alt="covenant_pic"
				description="A marketing website for a rocket company; I lead and did most of development on this website for my job at Reform Collective. This was an awesome project to work on that involved complex scrub animations, WebGL animations, had an amazing design overall, and I think has a very polished implementation with performant mobile animations."
			/>

			<ProjectCard
				bind:divElt={vvsbDiv}
				title='VV-SB Website'
				url="https://vvsbwebsite-production.up.railway.app/"
				src={vvsbPic}
				alt="vvsb_site_pic"
				description="A full-stack, production website for Vs Vbove So Below Presents (VV-SB), an SLC-based EDM even company - launching soon, fully designed and developed by me. Features a merch storefront, an API and a PostgreSQL database, S3 for photo storage, polished web animations, a custom CMS of sorts, and more. Later in development I started a v2 version using my custom, responsive starter template to up-grade the front-end (along with improved design)."
			/>


			<ProjectCard
				bind:divElt={hyphenateDiv}
				title='Hyphenate Website'
				url="https://hyphenate.ai/platform"
				src={hyphenatePic}
				alt="hyphenate_pic"
				description="A marketing website for an AI Finance company I contributed to and built for my job at Reform Collective. I did not make the home page but did build the Platform page (shown in the picture and linked), most of the CMS-driven Knowledge Hub (a blog), the About page, and more. The back-end CMS architecture involved dynamic forms involving third-party marketing integrations and other technical work."
			/>

			<ProjectCard
				bind:divElt={starterDiv}
				title='Creative Dev Starter Template'
				url="https://github.com/Marcus-Adair/starter_template_svelte"
				src={starterPic}
				alt="starter_template_pic"
				description="My own front-end-focused starter template (SvelteKit) with a custom-built responsive scaling system (vw-based) and Capsize CSS for precise typography (zero runtime cost - all transforms happen at build time). This template enables pixel-perfect UIs for consistent design-matching across screen sizes. Other advanced features included."
			/>

			<ProjectCard
				bind:divElt={portfolioDiv}
				title='My Portfolio (marcusadair.com)'
				url="https://github.com/Marcus-Adair/svelte_portfolio"
				src={mode.current === "light" ? portfolioPicV3Dark : portfolioPicV3}
				alt="portfolio_visual"
				description="My evolving personal website and dev portfolio. This site serves to showcase my skills and experience, and to also be a playground for me to program fun stuff. Built with TypeScript, SvelteKit, Tailwind, GSAP, and more."
			/>

			<ProjectCard
				bind:divElt={easyScrumDiv}
				title='Easy-Scrum'
				url="https://easyscrum.net"
				src={easyScrumPic}
				alt="easy_scrum_pic"
				description="A lightweight scrum board app I built. Create sessions, add color-coded boards and task notes, and collaborate with comments. Built with SvelteKit, Tailwind CSS, Drizzle, and shadcn-svelte. Uses Supabase for a production database and deployed with Railway."
			/>

			<ProjectCard
				bind:divElt={svelte2048Div}
				title='Svelte 2048'
				url="https://marcus-adair.github.io/svelte_2048/"
				src={svelte2048pic}
				alt="svelte_2048_pic"
				description="I recreated the 2048 sliding tile game using TypeScript, Svelte, Tailwind CSS, and GSAP. The app is fully animated, includes themes, and is deployed using GitHub Pages."
			/>

			<ProjectCard
				bind:divElt={tweakcnCloneDiv}
				title='tweakcn_clone'
				url="https://marcus-adair.github.io/tweakcn_clone/#theme-presets"
				src={tweakcnClonePic}
				alt="tweakcn_clone_pic"
				description="I built a clone of the front-end dashboard for tweakcn.com using TypeScript, Svelte, shadcn-svelte, TailWind CSS, and GSAP. Challenges included the various animations and advanced, animated theme switcher. Based on an older version of the website"
			/>

			<ProjectCard
				bind:divElt={odfDiv}
				title='On-Demand FakeQuakes'
				url='/projects/odf'
				src={odfDashPic}
				alt="odf_pic"
				description="For my MS project, and while working at the SCI Institute, I developed On-Demand FakeQuakes - a Python-based, full-stack web application (Python Plotly Dash, Flask) featuring an AWS Cloud workflow, a complex front-end map interface, a CI/CD pipeline using GitHub actions, and more."
			/>

			<ProjectCard
				bind:divElt={alpsDiv}
				title='ALPS'
				url='https://github.com/Marcus-Adair/alps_project'
				src={alpsPic}
				alt='alps_pic'
				description='I developed a Python CLI tool called ALPS (Automatic Least-Privilege Policy "Suggester") for a graduate Software & Systems Security course. ALPS parses AWS infrastructure code, identifies insecure IAM policies, and suggests alternatives.'
			/>

			<ProjectCard
				bind:divElt={elm2048Div}
				title='ELM 2048'
				url='https://marcus-adair.github.io/ELM_2048/'
				src={elm2048pic}
				alt='elm_2048_pic'
				description='For a Functional Programming graduate-level course in Spring 2024, I recreated the classic game 2048 using ELM, a fully-functional programming language (similar to Haskell) that compiles to JavaScript for creating UIs.'
			/>

			<ProjectCard
				bind:divElt={fdwDiv}
				title='FakeQuakes DAGMan Workflow (FDW)'
				url="https://github.com/Marcus-Adair/Accelerating-Data-Intensive-Seismic-Research-Through-Parallel-Workflow-Optimization-and-Federated-CI"
				src={fqsPaperPic}
				alt='fdw_pic'
				description={FdwDescription}
			/>

			<ProjectCard
				bind:divElt={sedeDiv}
				title='Spatial Enrichment Data Engine (SEDE)'
				url='https://drive.google.com/drive/folders/1p6R3zL03XLPOm3x2jNea5T9apxR6reDN?usp=sharing'
				src={sedePic}
				alt='sede_pic'
				description='I served as the front-end lead on a geocoding web application developed for my BS senior capstone project in collaboration with Idaho National Laboratory. I developed web components, harnessed an API to create a custom map interface, and more. The front-end was built with TypeScript, Angular, HTML, and CSS, and the back-end was .NET-based and written in C#.'
			/>
		</div>
</div>

{#snippet FdwDescription()}
	<span class="text-sm">While serving as an undergraduate research assistant, I developed FDW, a high-throughput workflow utilizing Bash, Python, Singularity (containerization), and more. FDW significantly accelerated premier earthquake simulation software using the <Link href="https://osg-htc.org/">Open Science Grid</Link>. The work resulted in a paper accepted at an SC23 workshop and published by the ACM.</span>
{/snippet}