<template>
    <div
        class="container mx-auto px-6 sm:px-10 md:px-20 lg:px-40 h-auto md:h-[70vh] flex flex-col md:flex-row items-center justify-between gap-10 md:gap-0">
        <!-- Левая часть -->
        <div class="relative max-w-xl text-center md:text-left">
            <div class="relative w-[80px] h-[30px] mb-6 mx-auto md:mx-0">
                <i
                    class="fas fa-quote-left absolute right-[60px] md:right-[100px] text-5xl sm:text-6xl text-[#36e4ea9c] top-[-20px] md:top-[-30px]"></i>
            </div>

            <h1 class="text-3xl sm:text-4xl md:text-5xl font-extrabold text-[#0277BD]">
                Byudjetda qiziqarli <br class="hidden sm:block" /> oilaviy sayohatlar
            </h1>

            <p class="mt-4 md:mt-6 mb-6 md:mb-8 text-base sm:text-lg md:text-xl text-[#0000008a] px-2 md:px-0">
                O'smirlar faqat mikroto'lqinli strelkalar ko'proq yashash, roman,
                animatsiyalar va qator. Makrosiz, natija ertaga ertaga zaharli bo'ladi.
            </p>

            <div class="uppercase text-[#0277BD] flex flex-col items-center md:items-start">
                <span class="text-lg sm:text-xl">- Ethan Jonson Va Oilasi</span>
                <p class="text-xs sm:text-sm text-[#0000008a] ml-0 md:ml-[15px]">
                    Karib Dengizi Safari
                </p>
            </div>
        </div>

        <!-- Правая часть -->
        <div class="flex flex-col items-center md:items-end">
            <div class="w-full sm:w-[500px] md:w-[600px] bg-[#fe3] ml-0 md:ml-[27px]">
                <img src="../images/memorable.jpg" alt="error" class="w-full md:w-[567px]" />
            </div>

            <div class="flex flex-col sm:flex-row gap-3 mt-3 justify-center md:justify-end">
                <div class="w-full sm:w-[305px] bg-[#36e4ea9c] pl-0 sm:pl-[27px] flex justify-center sm:justify-start">
                    <img src="../assets/hero-bg.jpg" alt="error" class="w-[90%] sm:w-[278px]" />
                </div>
                <div class="flex justify-center sm:justify-start">
                    <img src="../images/family.jpg" alt="error" class="w-[90%] sm:w-[278px]" />
                </div>
            </div>
        </div>
    </div>
</template>

<script setup></script>

<style scoped></style>
