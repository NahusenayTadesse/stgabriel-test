<script>

    import { MapPin, ClockFading, ClipboardClock } from "@lucide/svelte";
    
    let items = [
        { icon: MapPin, text: "Locate Us", description: "154 Newington butts, Kennington, London SE11 4RN" },
        { icon: ClockFading, text: "Open Hours", description: "Mon To Fri 9:00 AM - 9:00 PM" },
        { icon: ClipboardClock, text: "Reservation", description: "stgabrielcafe@yahoo.com" },
    ]
</script>


<div class="lg:w-9/10 justify-self-center lg:px-0 px-6 w-full lg:mt-40 mt-16 flex flex-col gap-10">
    <ul class="grid lg:grid-cols-3 grid-cols-1 gap-6">
        {#each items as item}
            <li class="flex flex-row lg:items-start items-start gap-2 p-4 border-gray-200 rounded-lg shadow-sm hover:shadow-lg transition-shadow duration-300">
                <item.icon size="48" class=" text-white mb-2 bg-secondary p-2 rounded-full"/>

                <div class="flex flex-col gap-1">
                     <h4 class="font-semibold text-secondary ">{item.text}</h4>
                <p class="text-gray-600">{item.description}</p>
                </div>
               
            </li>
        {/each}
    </ul>


    <div class="grid lg:grid-cols-2 grid-cols-1 gap-16 mt-20 rounded-lg justify-between items-start">
        <img src="/images/image.webp" alt="" class="rounded-lg">
        <div class="">
            <h4 class="text-foreground">The Story</h4>
            <p class="text-foreground">
                At St. Gabriel Ethiopian Delicatessen, our journey began with a passion for sharing the vibrant flavors and rich traditions of Ethiopia with the world. From our humble beginnings, we've grown into a beloved spot in London, where the community comes together to enjoy authentic, healthy, and delicious meals. Every dish we serve is a tribute to our heritage, crafted with the freshest ingredients and a deep respect for the culinary arts of our homeland.
            </p>
        </div>
    </div>

    
</div>

