<script lang="ts">
	import { onMount } from 'svelte';
	import { gsap } from 'gsap';

    let windowWidth = 0;
    let windowHeight = 0;

	onMount(() => {

        windowWidth = window.innerWidth;
        windowHeight = window.innerHeight;


		// Create a master timeline
		const tl = gsap.timeline();

        // Set initial state 2 column - positioned above viewport
		tl.set([
			'#img-1-2',
			'#img-2-2', 
			'#img-3-2',
			'#img-4-2',
            '#img-1-4',
			'#img-2-4', 
			'#img-3-4',
			'#img-4-4',
		], {
			y: '-100vh',
			opacity: 1,
			force3D: true
		});

		// Set initial state for center column - positioned below viewport
		tl.set([
            '#img-1-1',
			'#img-2-1', 
			'#img-3-1',
			'#img-4-1',
			'#img-1-3',
			'#img-2-3', 
			'#img-3-3',
			'#img-4-3',
			'#img-1-5',
			'#img-2-5', 
			'#img-3-5',
			'#img-4-5',
		], {
			y: '100vh',
			opacity: 1,
			force3D: true
		});


		// Single continuous movement: Preview flows seamlessly into main animation
		tl.to('#img-1-3', {
			y: '85vh', // Move up just enough to show a preview
			duration: 0.6,
			ease: 'power1.out',
			force3D: true
		}, 0.2);
        

        function addMainAni(ids: string[]) {
		tl.to(ids, {
			y: 0,
			opacity: 1,
			duration: 2.2,
			ease: 'power4.inOut',
			stagger: 0.3,
			force3D: true
		}, 0.6); // Overlap timing creates continuous flow
        }

        addMainAni([
            '#img-1-1',
			'#img-2-1', 
			'#img-3-1',
			'#img-4-1',
        ])

        addMainAni([
            '#img-1-3',
			'#img-2-3', 
			'#img-3-3',
			'#img-4-3',
        ])

        addMainAni([
            '#img-1-5',
			'#img-2-5', 
			'#img-3-5',
			'#img-4-5',
        ])

        addMainAni([
            '#img-4-2',
			'#img-3-2', 
			'#img-2-2',
			'#img-1-2',
        ])

        addMainAni([
            '#img-4-4',
			'#img-3-4', 
			'#img-2-4',
			'#img-1-4',
        ])

        const img = document.querySelector('#img-3-3');

        const rect = img!!.getBoundingClientRect();

        tl.to("#img-3-3", {
            x: -rect.left,
            y: -rect.top,
            width: "100vw",
            height: "100vh",
            zIndex: 1000,
            ease: "power2.inOut",
            duration: 2
        }, 3)

	});
</script>

<div class="grid-container">
	<!-- Row 1 -->
	<div class="image-wrapper" id="img-1-1">
		<img src="https://picsum.photos/400/400?random=1" alt="Photo 1" />
	</div>
	<div class="image-wrapper" id="img-1-2">
		<img src="https://picsum.photos/400/400?random=2" alt="Photo 2" />
	</div>
	<div class="image-wrapper" id="img-1-3">
		<img src="https://picsum.photos/400/400?random=3" alt="Photo 3" />
	</div>
	<div class="image-wrapper" id="img-1-4">
		<img src="https://picsum.photos/400/400?random=4" alt="Photo 4" />
	</div>
	<div class="image-wrapper" id="img-1-5">
		<img src="https://picsum.photos/400/400?random=5" alt="Photo 5" />
	</div>
	
	<!-- Row 2 -->
	<div class="image-wrapper" id="img-2-1">
		<img src="https://picsum.photos/400/400?random=6" alt="Photo 6" />
	</div>
	<div class="image-wrapper" id="img-2-2">
		<img src="https://picsum.photos/400/400?random=7" alt="Photo 7" />
	</div>
	<div class="image-wrapper" id="img-2-3">
		<img src="https://picsum.photos/400/400?random=8" alt="Photo 8" />
	</div>
	<div class="image-wrapper" id="img-2-4">
		<img src="https://picsum.photos/400/400?random=9" alt="Photo 9" />
	</div>
	<div class="image-wrapper" id="img-2-5">
		<img src="https://picsum.photos/400/400?random=10" alt="Photo 10" />
	</div>
	
	<!-- Row 3 -->
	<div class="image-wrapper" id="img-3-1">
		<img src="https://picsum.photos/400/400?random=11" alt="Photo 11" />
	</div>
	<div class="image-wrapper" id="img-3-2">
		<img src="https://picsum.photos/400/400?random=12" alt="Photo 12" />
	</div>
	<div class="image-wrapper" id="img-3-3">
		<img src={"https://picsum.photos/" + windowWidth + "/" + windowHeight + "?random=13&greyscale"} alt="Photo 13" />
	</div>
	<div class="image-wrapper" id="img-3-4">
		<img src="https://picsum.photos/400/400?random=14" alt="Photo 14" />
	</div>
	<div class="image-wrapper" id="img-3-5">
		<img src="https://picsum.photos/400/400?random=15" alt="Photo 15" />
	</div>
	
	<!-- Row 4 -->
	<div class="image-wrapper" id="img-4-1">
		<img src="https://picsum.photos/400/400?random=16" alt="Photo 16" />
	</div>
	<div class="image-wrapper" id="img-4-2">
		<img src="https://picsum.photos/400/400?random=17" alt="Photo 17" />
	</div>
	<div class="image-wrapper" id="img-4-3">
		<img src="https://picsum.photos/400/400?random=18" alt="Photo 18" />
	</div>
	<div class="image-wrapper" id="img-4-4">
		<img src="https://picsum.photos/400/400?random=19" alt="Photo 19" />
	</div>
	<div class="image-wrapper" id="img-4-5">
		<img src="https://picsum.photos/400/400?random=20" alt="Photo 20" />
	</div>
</div>

<style>
	.controls {
		position: fixed;
		top: 20px;
		left: 20px;
		z-index: 1000;
		display: flex;
		gap: 10px;
	}

	button {
		padding: 10px 20px;
		background: #333;
		color: white;
		border: none;
		border-radius: 5px;
		cursor: pointer;
		font-size: 14px;
		transition: background 0.2s;
	}

	button:hover {
		background: #555;
	}

	.grid-container {
		display: grid;
		grid-template-columns: repeat(5, minmax(0, 1fr));
		grid-template-rows: repeat(4, minmax(0, 1fr));
		gap: 2rem;
		padding: 2rem;
		height: 100vh;
		width: 100vw;
		box-sizing: border-box;
		overflow: hidden;
		background-color: #1a1a1a;
	}

	.image-wrapper {
		display: flex;
		justify-content: center;
		align-items: center;
		background: #2a2a2a;
		border-radius: 4px;
        padding: 0;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
		min-height: 0;
		min-width: 0;
	}

	.image-wrapper:hover {
		transform: scale(1.02);
	}

	img {
		width: 100%;
		height: 100%;
		max-width: 100%;
		max-height: 100%;
		object-fit: cover;
		border-radius: 4px;
		aspect-ratio: 1;
	}

	/* Make sure the grid fills the viewport */
	:global(body) {
		margin: 0;
		padding: 0;
		overflow: hidden;
		background-color: #1a1a1a;
	}

	:global(html) {
		height: 100%;
		overflow: hidden;
		background-color: #1a1a1a;
	}
</style>
