<template>
  <nav class="border-gray-200 bg-neutral-primary dark:bg-gray-900">
    <div class="flex flex-wrap items-center justify-between max-w-screen-xl p-4 mx-auto">
      <a href="https://flowbite.com/" class="flex items-center space-x-3 rtl:space-x-reverse">
          <img src="https://flowbite.com/docs/images/logo.svg" class="h-7" alt="Flowbite Logo" />
          <span class="self-center text-xl font-semibold text-heading whitespace-nowrap">Acacia</span>
      </a>
      <button data-collapse-toggle="navbar-default" type="button" class="inline-flex items-center justify-center w-10 h-10 p-2 text-sm text-body rounded-base md:hidden hover:bg-neutral-secondary-soft hover:text-heading focus:outline-none focus:ring-2 focus:ring-neutral-tertiary" aria-controls="navbar-default" aria-expanded="false">
          <span class="sr-only">Open main menu</span>
          <svg class="w-6 h-6" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24"><path stroke="currentColor" stroke-linecap="round" stroke-width="2" d="M5 7h14M5 12h14M5 17h14"/></svg>
      </button>
      <div class="hidden w-full md:block md:w-auto" id="navbar-default">
        <ul class="flex flex-col p-4 mt-4 font-medium border md:p-0 border-default rounded-base bg-neutral-secondary-soft md:flex-row md:space-x-8 rtl:space-x-reverse md:mt-0 md:border-0 md:bg-neutral-primary">
          <li>
            <RouterLink 
            to="/" 
            active-class="text-blue-700" 
            exact-active-class="text-blue-700" 
            class="block px-3 py-2 rounded md:bg-transparent md:p-0" aria-current="page">Home</RouterLink>
          </li>
          <li>
            <RouterLink 
            to="/about" 
            active-class="text-blue-700" 
            class="block px-3 py-2 rounded md:bg-transparent md:p-0">About</RouterLink>
          </li>
          <li>
            <RouterLink 
            to="/Categories" 
            active-class="text-blue-700" 
            class="block px-3 py-2 rounded md:bg-transparent md:p-0">Categories</RouterLink>
          </li>
          <li>
            <RouterLink 
            to="/login" 
            active-class="text-blue-700" 
            class="block px-3 py-2 rounded md:bg-transparent md:p-0">Login</RouterLink>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>