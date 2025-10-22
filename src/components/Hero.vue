<template>
    <section
        class="relative bg-[url('/src/assets/hero-bg.jpg')] bg-cover bg-center bg-fixed text-white h-auto md:h-[80vh] flex items-center">
        <!-- Полупрозрачный оверлей для читаемости -->

        <div
            class="relative z-10 container mx-auto px-6 sm:px-10 md:px-20 lg:px-40 flex flex-col md:flex-row justify-between items-center md:items-start gap-10 py-10 md:py-0">
            <!-- Левая часть -->
            <div class="text-center md:text-left">
                <h1 class="text-3xl sm:text-4xl font-semibold">
                    <span class="text-yellow-300">Family</span> Tour
                </h1>

                <!-- SVG декоративная линия -->
                <div
                    class="relative w-[60px] h-[25px] overflow-hidden flex items-center justify-center mx-auto md:mx-0 mt-3">
                    <svg class="absolute inset-0 w-full h-full" viewBox="0 0 70 18" fill="none"
                        xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
                        <g stroke="#FFD700" stroke-width="1.5" stroke-linecap="square" stroke-miterlimit="10">
                            <path d="M10,0L-8,18" />
                            <path d="M20,0L2,18" />
                            <path d="M30,0L12,18" />
                            <path d="M40,0L22,18" />
                            <path d="M50,0L32,18" />
                            <path d="M60,0L42,18" />
                            <path d="M70,0L52,18" />
                        </g>
                    </svg>
                </div>
            </div>

            <!-- Правая часть -->
            <div
                class="relative w-full sm:w-[400px] md:w-[520px] bg-[#FFF176] text-[#0277BD] shadow-lg px-6 sm:px-10 py-8 md:py-12">
                <h1 class="text-3xl sm:text-5xl md:text-6xl font-extrabold leading-tight mb-4">
                    Qish qahratonida<br class="hidden sm:block" />issiq yoz
                </h1>

                <p class="text-lg sm:text-xl md:text-2xl font-light text-black/70 mb-6">
                    Biz bilan yozni his qiling
                </p>

                <a href="#"
                    class="inline-flex items-center gap-3 text-[#0277BD] uppercase text-sm sm:text-base font-semibold border-b-2 border-[#0277BD]/30 hover:border-[#0277BD] transition-all duration-300">
                    <span>Biz bilan</span>
                    <i
                        class="fa-solid fa-plane-departure text-[#0277BD] transition-transform duration-300 group-hover:translate-x-1"></i>
                </a>
            </div>
        </div>
    </section>
</template>

<script setup></script>

<style scoped></style>
