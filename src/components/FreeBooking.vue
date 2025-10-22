<template>
    <section class="bg-black/10 py-16">
        <div class="container mx-auto px-6 md:px-16 lg:px-28">
            <!-- Верхний блок -->
            <div
                class="flex flex-col-reverse lg:flex-row items-center justify-center lg:justify-between gap-10 lg:gap-24">
                <!-- Изображение (старый стиль) -->
                <div class="sm:w-[289px] md:w-[400px] lg:w-[567px]">
                    <img src="../images/family.jpg" alt="error" class="w-[567px] h-[180px] object-cover" />
                </div>

                <!-- Заголовок -->
                <div class="text-center lg:text-left">
                    <div class="relative w-[80px] h-[30px] mb-6 mx-auto lg:mx-0">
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
                    <h1 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-[#0277BD] leading-snug">
                        Oilaviy sayohatlar qanday boshlanadi ?
                    </h1>
                </div>
            </div>

            <!-- Нижний блок шагов -->
            <div class="flex flex-col md:flex-row items-start justify-between gap-10 mt-16 text-left">
                <!-- 1 -->
                <div class="w-96">
                    <span class="text-[#00E5FF] text-5xl font-light">1.</span>
                    <h2 class="text-[#0277BD] font-bold text-2xl mb-2 ml-10">
                        Paketlarni Ko‘rib Chiqish
                    </h2>
                    <p class="text-[#0000008a] font-light ml-10">
                        Bizning veb-saytimizga tashrif buyuring va dam olish uchun mo‘ljallangan
                        paketlarni ko‘rib chiqing.
                    </p>
                </div>

                <!-- 2 -->
                <div class="w-96">
                    <span class="text-[#00E5FF] text-5xl font-light">2.</span>
                    <h2 class="text-[#0277BD] font-bold text-2xl mb-2 ml-10">
                        Sayohat Tafsilotlarini To‘ldiring
                    </h2>
                    <p class="text-[#0000008a] font-light ml-10">
                        Sayohat shakli tafsilotlarini to‘ldiring va paketingizni onlayn xarid qiling.
                    </p>
                </div>

                <!-- 3 -->
                <div class="w-96">
                    <span class="text-[#00E5FF] text-5xl font-light">3.</span>
                    <h2 class="text-[#0277BD] font-bold text-2xl mb-2 ml-10">Ketishga tayyorlaning</h2>
                    <p class="text-[#0000008a] font-light ml-10">
                        Xaltalar bilan tayyor bo‘ling, biz sizni uyingizdan olib ketamiz.
                    </p>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup></script>

<style scoped></style>
