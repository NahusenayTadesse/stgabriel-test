<script lang="ts">
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "$lib/components/ui/card";
	import { Badge } from "$lib/components/ui/badge";
	import { CalendarIcon, UsersIcon, ClockIcon, CheckIcon } from "@lucide/svelte";
	
	import BookingForm from "./booking-form.svelte";
	import BookingInfo from "./booking-info.svelte";
	import HeroSection from "$lib/components/HeroSection.svelte";

	const bookingFeatures = ["Instant confirmation", "Special dietary requirements", "Group bookings welcome", "Flexible cancellation policy"];
</script>

<div class="min-h-screen">
	<!-- Hero Section -->
	<HeroSection title="Book Your Table" subtitle="Reserve Your Ethiopian Experience" description="Secure your spot at St. Gabriel Ethiopian Delicatessen and prepare for an authentic culinary journey through the flavors of Ethiopia." imageSrc="/images/photo (8).webp" />

	<!-- Booking Section -->
	<section class="py-16">
		<div class="container mx-auto px-4 max-w-6xl">
			<div class="text-center mb-12">
				<Badge variant="secondary" class="mb-4">Make a Reservation</Badge>
				<h2 class="text-3xl font-bold mb-6">Reserve Your Table</h2>
				<p class="text-lg text-muted-foreground max-w-2xl mx-auto">Book your table in advance to ensure the best dining experience. We recommend reservations, especially for weekends and larger groups.</p>
			</div>

			<div class="grid lg:grid-cols-3 gap-8">
				<!-- Booking Form -->
				<div class="lg:col-span-2">
					<BookingForm />
				</div>

				<!-- Booking Information -->
				<div class="space-y-6">
					<BookingInfo />

					<!-- Features -->
					<Card>
						<CardHeader>
							<CardTitle class="flex items-center gap-2">
								<CheckIcon class="w-5 h-5 text-primary" />
								Why Book With Us
							</CardTitle>
						</CardHeader>
						<CardContent>
							<ul class="space-y-3">
								{#each bookingFeatures as feature}
									<li class="flex items-center gap-2">
										<CheckIcon class="w-4 h-4 text-primary shrink-0" />
										<span class="text-sm">{feature}</span>
									</li>
								{/each}
							</ul>
						</CardContent>
					</Card>
				</div>
			</div>
		</div>
	</section>

	<!-- Special Events -->
	<section class="py-16 bg-muted/30">
		<div class="container mx-auto px-4 max-w-4xl">
			<div class="text-center mb-8">
				<Badge variant="secondary" class="mb-4">Special Events</Badge>
				<h2 class="text-3xl font-bold mb-6">Private Dining & Events</h2>
				<p class="text-lg text-muted-foreground mb-8">Planning a special celebration? We offer private dining experiences and can accommodate groups for birthdays, corporate events, and cultural celebrations.</p>
			</div>

			<div class="grid md:grid-cols-3 gap-6">
				<Card>
					<CardHeader>
						<CardTitle class="flex items-center gap-2">
							<UsersIcon class="w-5 h-5 text-primary" />
							Group Dining
						</CardTitle>
						<CardDescription>Perfect for celebrations</CardDescription>
					</CardHeader>
					<CardContent>
						<p class="text-sm text-muted-foreground">Groups of 8+ can enjoy our special group menu with traditional Ethiopian sharing platters.</p>
					</CardContent>
				</Card>

				<Card>
					<CardHeader>
						<CardTitle class="flex items-center gap-2">
							<CalendarIcon class="w-5 h-5 text-primary" />
							Cultural Events
						</CardTitle>
						<CardDescription>Ethiopian celebrations</CardDescription>
					</CardHeader>
					<CardContent>
						<p class="text-sm text-muted-foreground">Join us for special Ethiopian holidays and cultural events throughout the year.</p>
					</CardContent>
				</Card>

				<Card>
					<CardHeader>
						<CardTitle class="flex items-center gap-2">
							<ClockIcon class="w-5 h-5 text-primary" />
							Coffee Ceremony
						</CardTitle>
						<CardDescription>Traditional experience</CardDescription>
					</CardHeader>
					<CardContent>
						<p class="text-sm text-muted-foreground">Book our traditional Ethiopian coffee ceremony for an authentic cultural experience.</p>
					</CardContent>
				</Card>
			</div>
		</div>
	</section>
</div>
