<template>
    <footer class="bg-white text-[#0000008a] py-10">
        <div class="container mx-auto px-6 sm:px-10 md:px-16 lg:px-24 flex flex-col md:flex-row justify-between gap-10">
            <!-- Логотип -->
            <div>
                <h1 class="text-3xl text-black">
                    <span class="text-yellow-300">Family</span> Tour
                </h1>
                <div class="relative w-[60px] h-[25px] overflow-hidden flex items-center justify-center mt-2">
                    <svg class="absolute inset-0 w-full h-full" viewBox="0 0 60 18" fill="none"
                        xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
                        <g stroke="#FFD700" stroke-width="1.5" stroke-linecap="square" stroke-miterlimit="10">
                            <path d="M10,0L-8,18" />
                            <path d="M20,0L2,18" />
                            <path d="M30,0L12,18" />
                            <path d="M40,0L22,18" />
                            <path d="M50,0L32,18" />
                            <path d="M60,0L42,18" />
                        </g>
                    </svg>
                </div>
            </div>

            <!-- Колонки -->
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-8 text-sm sm:text-base">
                <!-- Xizmatlar -->
                <div>
                    <h4 class="font-semibold mb-4">Xizmatlar</h4>
                    <ul class="space-y-2">
                        <li>Sayohatlar</li>
                        <li>Mehmonxonalar</li>
                        <li>Aviachiptalar</li>
                    </ul>
                </div>

                <!-- Kompaniya haqida -->
                <div>
                    <h4 class="font-semibold mb-4">Kompaniya</h4>
                    <ul class="space-y-2">
                        <li>Biz haqimizda</li>
                        <li>Maxfiylik siyosati</li>
                    </ul>
                </div>

                <!-- Aloqa -->
                <div>
                    <h4 class="font-semibold mb-4">Aloqa</h4>
                    <ul class="space-y-2">
                        <li>+998 98 576 00 30</li>
                    </ul>
                </div>
            </div>
        </div>
    </footer>
</template>

<script setup></script>

<style scoped></style>
