<script lang="ts">
	import { Card } from "$lib/components/ui/card";
	import { Badge } from "$lib/components/ui/badge";
	import { MapPinIcon, PhoneIcon, MailIcon, HeartIcon } from "@lucide/svelte";
	import FooterSection from "./footer-section.svelte";
	import SocialLinks from "./social-link.svelte";
</script>

<footer class="bg-secondary/30 border-t mt-16">
	<div class="container mx-auto px-4 py-12">
		<div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
			<!-- Restaurant Info -->
			<FooterSection title="">
				<img src="/Logo.svg" alt="">
					<p class="text-sm text-muted-foreground mb-4">Authentic Ethiopian cuisine in the heart of London, serving traditional dishes with love and heritage.</p>
				<div class="space-y-2 text-sm">
					<div class="flex items-center gap-2">
						<MapPinIcon class="w-4 h-4 text-primary" />
						<span>123 Ethiopian Way, Camden, London</span>
					</div>
					<div class="flex items-center gap-2">
						<PhoneIcon class="w-4 h-4 text-primary" />
						<span>+44 20 7123 4567</span>
					</div>
					<div class="flex items-center gap-2">
						<MailIcon class="w-4 h-4 text-primary" />
						<span>info@stgabrielethiopian.co.uk</span>
					</div>
				</div>
			</FooterSection>

			<!-- Opening Hours -->
			<FooterSection title="Opening Hours">
				<div class="space-y-2 text-sm">
					<div class="flex justify-between">
						<span>Monday - Thursday</span>
						<span class="text-muted-foreground">12:00 - 22:00</span>
					</div>
					<div class="flex justify-between">
						<span>Friday - Saturday</span>
						<span class="text-muted-foreground">12:00 - 23:00</span>
					</div>
					<div class="flex justify-between">
						<span>Sunday</span>
						<span class="text-muted-foreground">13:00 - 21:00</span>
					</div>
				</div>
				<!-- <Badge variant="secondary" class="mt-4">Closed on major holidays</Badge> -->
			</FooterSection>

			<!-- Quick Links -->
			<FooterSection title="Quick Links">
				<div class="space-y-2 text-sm">
					<a href="/" class="block text-muted-foreground hover:text-primary transition-colors">Home</a>
					<a href="/about" class="block text-muted-foreground hover:text-primary transition-colors">About Us</a>
					<a href="/menu" class="block text-muted-foreground hover:text-primary transition-colors">Our Menu</a>
					<a href="/booking" class="block text-muted-foreground hover:text-primary transition-colors">Book a Table</a>
					<a href="/contact" class="block text-muted-foreground hover:text-primary transition-colors">Contact Us</a>
				</div>
			</FooterSection>

			<!-- Social & Newsletter -->
			<FooterSection title="Stay Connected">
				<p class="text-sm text-muted-foreground mb-4">Follow us for updates on special events and new dishes.</p>
				<SocialLinks />
				<!-- <div class="mt-6">
					<Badge variant="outline" class="w-full justify-center py-2">Ethiopian Cultural Events</Badge>
				</div> -->
			</FooterSection>
		</div>

		<!-- Bottom Bar -->
		<div class="border-t border-border/50 mt-8 pt-8 text-center">
			<p class="text-sm text-muted-foreground flex items-center justify-center gap-1">
				Made with <HeartIcon class="w-4 h-4 text-red-500" /> for the Ethiopian community in London
			</p>
			<p class="text-xs text-muted-foreground mt-2">© {new Date().getFullYear()} St. Gabriel Ethiopian Delicatessen. All rights reserved.</p>
		</div>
	</div>
</footer>
