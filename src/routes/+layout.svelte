<script lang="ts">
	import education from '$lib/assets/education.png';
	import "../app.css";
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={education} />
</svelte:head>

{@render children()}
