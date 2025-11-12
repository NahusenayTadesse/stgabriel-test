<script lang="ts">
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "$lib/components/ui/card";
	import { Button } from "$lib/components/ui/button";
	import { Input } from "$lib/components/ui/input";
	import { Label } from "$lib/components/ui/label";
	import { Textarea } from "$lib/components/ui/textarea";
	import { Select, SelectContent, SelectItem, SelectTrigger } from "$lib/components/ui/select";
	import { Calendar } from "$lib/components/ui/calendar";
	import { Popover, PopoverContent, PopoverTrigger } from "$lib/components/ui/popover";
	import { CalendarIcon, ClockIcon } from "@lucide/svelte";
	import { getLocalTimeZone, today } from "@internationalized/date";

	let selectedDate = $state(today(getLocalTimeZone()));
	let selectedTime = $state("19:00");
	let partySize = $state("2");
	let name = $state("");
	let email = $state("");
	let phone = $state("");
	let specialRequests = $state("");

	const timeSlots = ["12:00", "12:30", "13:00", "13:30", "14:00", "14:30", "17:00", "17:30", "18:00", "18:30", "19:00", "19:30", "20:00", "20:30", "21:00", "21:30"];

	const partySizes = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10+"];

	function handleSubmit(event: Event) {
		event.preventDefault();
		// Handle form submission
		console.log("Booking submitted:", {
			date: selectedDate,
			time: selectedTime,
			partySize,
			name,
			email,
			phone,
			specialRequests,
		});
	}
</script>

<Card>
	<CardHeader>
		<CardTitle>Make a Reservation</CardTitle>
		<CardDescription>Fill in your details to book your table</CardDescription>
	</CardHeader>
	<CardContent class="space-y-6">
		<form onsubmit={handleSubmit} class="space-y-6">
			<!-- Date and Time Selection -->
			<div class="grid md:grid-cols-2 gap-4">
				<div class="space-y-2">
					<Label>Date</Label>
					<Popover>
						<PopoverTrigger>
							{#snippet child({ props })}
								<Button variant="outline" class="w-full justify-start" {...props}>
									<CalendarIcon class="mr-2 h-4 w-4" />
									{selectedDate.toString()}
								</Button>
							{/snippet}
						</PopoverTrigger>
						<PopoverContent class="w-auto p-0" align="start">
							<Calendar type="single" bind:value={selectedDate} />
						</PopoverContent>
					</Popover>
				</div>

				<div class="space-y-2">
					<Label>Time</Label>
					<Select type="single" bind:value={selectedTime}>
						<SelectTrigger>
							<ClockIcon class="mr-2 h-4 w-4" />
							{selectedTime}
						</SelectTrigger>
						<SelectContent>
							{#each timeSlots as time}
								<SelectItem value={time}>{time}</SelectItem>
							{/each}
						</SelectContent>
					</Select>
				</div>
			</div>

			<!-- Party Size -->
			<div class="space-y-2">
				<Label>Party Size</Label>
				<Select type="single" bind:value={partySize}>
					<SelectTrigger>
						{partySize}
						{partySize === "1" ? "person" : "people"}
					</SelectTrigger>
					<SelectContent>
						{#each partySizes as size}
							<SelectItem value={size}>
								{size}
								{size === "1" ? "person" : "people"}
							</SelectItem>
						{/each}
					</SelectContent>
				</Select>
			</div>

			<!-- Contact Information -->
			<div class="grid md:grid-cols-2 gap-4">
				<div class="space-y-2">
					<Label for="name">Full Name *</Label>
					<Input id="name" bind:value={name} placeholder="Your full name" required />
				</div>
				<div class="space-y-2">
					<Label for="email">Email *</Label>
					<Input id="email" type="email" bind:value={email} placeholder="your@email.com" required />
				</div>
			</div>

			<div class="space-y-2">
				<Label for="phone">Phone Number *</Label>
				<Input id="phone" type="tel" bind:value={phone} placeholder="+44 20 1234 5678" required />
			</div>

			<!-- Special Requests -->
			<div class="space-y-2">
				<Label for="requests">Special Requests</Label>
				<Textarea id="requests" bind:value={specialRequests} placeholder="Any dietary requirements, allergies, or special occasions..." rows={3} />
			</div>

			<!-- Submit Button -->
			<Button type="submit" class="w-full" size="lg">Confirm Reservation</Button>
		</form>
	</CardContent>
</Card>
