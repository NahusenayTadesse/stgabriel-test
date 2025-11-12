
<script>
  import { Button } from "$lib/components/ui/button/index.js";
  

</script>


<section class="w-full bg-primary text-secondary lg:h-screen h-auto 
grid lg:grid-cols-2 grid-cols-1 items-center px-4 py-10 lg:px-32 bg-[url('/images/mobhero.webp')] lg:bg-none bg-cover bg-center">
  <div class="flex flex-col gap-6 w-full">
    <h1 class="font-bold lg:text-secondary text-white lg:text-start text-center">Welcome to St. Gabriel Ethiopian
Delicatessen</h1>
    <p class="lg:text-accent text-gray-100 lg:text-start text-center">Experience the warmth and tradition of Ethiopian cuisine, crafted with love and served with care. </p>
    <div class="flex gap-4 justify-center lg:justify-start">
      <Button size="lg" >Get Involved</Button>
      <Button variant="outline" class="ring-white lg:ring-secondary lg:text-secondary text-white" size="lg">Learn More</Button>
    </div>
  </div>
  <div class="lg:flex justify-end items-center hidden">
    <img src="/images/hero.webp" alt="St. Gabriel's Church" class="rounded w-lg -mb-48  h-auto max-w-md lg:max-w-full"/>
  </div>

</section>