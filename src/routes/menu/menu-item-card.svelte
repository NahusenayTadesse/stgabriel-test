<script lang="ts">
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "$lib/components/ui/card";
	import { Badge } from "$lib/components/ui/badge";
	import { LeafIcon, FlameIcon } from "@lucide/svelte";

	interface MenuItem {
		name: string;
		description: string;
		price: string;
		spicy: boolean;
		vegetarian: boolean;
	}

	interface Props {
		item: MenuItem;
	}

	let { item }: Props = $props();
</script>

<Card class="hover:shadow-md transition-shadow">
	<CardHeader class="pb-3">
		<div class="flex justify-between items-start gap-4">
			<div class="flex-1">
				<CardTitle class="text-lg flex items-center gap-2">
					{item.name}
					<div class="flex gap-1">
						{#if item.vegetarian}
							<LeafIcon class="w-4 h-4 text-green-600" />
						{/if}
						{#if item.spicy}
							<FlameIcon class="w-4 h-4 text-red-500" />
						{/if}
					</div>
				</CardTitle>
			</div>
			<Badge variant="secondary" class="font-semibold">
				{item.price}
			</Badge>
		</div>
	</CardHeader>
	<CardContent>
		<CardDescription class="text-sm leading-relaxed">
			{item.description}
		</CardDescription>
	</CardContent>
</Card>
