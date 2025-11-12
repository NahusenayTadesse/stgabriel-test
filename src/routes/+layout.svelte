<script lang="ts">
	import '../app.css';
	import favicon from '/Logo.svg';
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/footer/footer.svelte';

	let { children } = $props();
	
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Header  />

{@render children()}

<Footer />


