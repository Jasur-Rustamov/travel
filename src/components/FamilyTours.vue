<template>
    <section
        class="container mx-auto px-6 sm:px-10 md:px-20 lg:px-36 py-10 md:py-20 flex flex-col-reverse md:flex-row items-center justify-between gap-10">
        <!-- Левая часть -->
        <div class="text-center md:text-left max-w-lg">
            <!-- SVG линия -->
            <div class="relative w-[80px] h-[30px] mb-6 mx-auto md:mx-0">
                <svg class="absolute inset-0 w-full h-full" viewBox="0 0 60 18" fill="none"
                    xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
                    <g stroke="#00E5FF" stroke-width="2" stroke-linecap="square" stroke-miterlimit="10">
                        <path d="M10,0L-8,18" />
                        <path d="M20,0L2,18" />
                        <path d="M30,0L12,18" />
                        <path d="M40,0L22,18" />
                        <path d="M50,0L32,18" />
                        <path d="M60,0L42,18" />
                    </g>
                </svg>
            </div>

            <!-- Заголовок -->
            <h1 class="text-3xl sm:text-4xl md:text-5xl font-extrabold text-[#0277BD] leading-snug">
                Oilaviy sayohatlar
            </h1>

            <!-- Текст -->
            <p class="mt-4 md:mt-6 mb-6 md:mb-8 text-base sm:text-lg md:text-xl text-[#0000008a]">
                Oilaviy sayohat qilish uchun issiq o'lkalar, tropik manzillar va
                qiziqarli sarguzashtlar.
            </p>

            <!-- Кнопка -->
            <a href="#"
                class="inline-flex items-center gap-2 text-[#0277BD] uppercase font-semibold border-b-2 border-[#0277BD]/20 hover:border-[#0277BD] transition-all duration-300 pb-1 group">
                <span>Batafsil</span>
                <i
                    class="fa-solid fa-angles-right text-sm transition-transform duration-300 group-hover:translate-x-1"></i>
            </a>
        </div>

        <!-- Правая часть -->
        <div class="flex flex-col items-center md:items-end w-full md:w-[60%]">
            <!-- Большое изображение -->
            <div
                class="relative w-full sm:w-[350px] md:w-[600px] rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-500">
                <img src="../images/new1.jpg" alt="Family travel"
                    class="w-full h-auto object-cover hover:scale-105 transition-transform duration-500" />
            </div>

            <!-- Два маленьких изображения -->
            <div class="flex flex-col sm:flex-row mt-4 gap-4 justify-center md:justify-end">
                <div
                    class="w-full sm:w-[280px] rounded-2xl overflow-hidden shadow-md hover:shadow-xl transition-all duration-500">
                    <img src="../images/new2.webp" alt="Travel 2"
                        class="w-full h-auto object-cover hover:scale-105 transition-transform duration-500" />
                </div>

                <div
                    class="w-full sm:w-[280px] md:w-[330px] rounded-2xl overflow-hidden shadow-md hover:shadow-xl transition-all duration-500">
                    <img src="../images/new3.jpg" alt="Travel 3"
                        class="w-full h-auto object-cover hover:scale-105 transition-transform duration-500" />
                </div>
            </div>
        </div>
    </section>
</template>

<script setup>
</script>

<style scoped></style>
