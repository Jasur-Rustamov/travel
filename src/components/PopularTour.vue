<template>
    <div class="bg-black/10 h-auto md:h-[90vh] pb-10">
        <div class="container mx-auto px-4 sm:px-10 md:px-20 lg:px-40">
            <!-- Верхний блок -->
            <div class="flex flex-col md:flex-row items-center justify-center gap-10 md:gap-20 pt-10 md:pt-20">
                <div class="w-full sm:w-[500px] md:w-[600px] bg-[#fe3]">
                    <img src="../images/popular.jpg" alt="error"
                        class="w-full md:w-[567px] md:ml-[33px] h-[180px] object-cover" />
                </div>
                <div class="text-center md:text-left mt-6 md:mt-0">
                    <div class="relative w-[80px] h-[30px] mb-4 md:mb-6 mx-auto md:mx-0">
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
                    <h1 class="text-3xl sm:text-4xl md:text-5xl font-bold text-[#0277BD]">
                        Mashhur Tur <br class="hidden sm:block" />
                        Paketlari
                    </h1>
                </div>
            </div>

            <!-- Карточки -->
            <div
                class="flex flex-col sm:flex-row sm:flex-wrap md:flex-nowrap items-center justify-center gap-10 md:gap-20 md:mt-20">
                <!-- 1 -->
                <div class="w-[280px] sm:w-[289px] bg-white pb-10">
                    <div class="relative">
                        <img src="../images/1.jpg" alt="error" class="w-full h-[163px] object-cover" />
                        <span
                            class="absolute top-0 right-0 text-white text-xs w-20 h-7 bg-[#00DDFF] flex justify-center items-center uppercase">
                            popular
                        </span>
                    </div>
                    <div class="w-[90%] mx-auto flex flex-col gap-3 mt-5">
                        <h1 class="text-[#0277BD] font-bold text-lg md:text-xl my-2">
                            Madrid Shahar Safari
                        </h1>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Prado muzeyiga navbatsiz kirish</p>
                        </div>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Bernabéu Stadioniga Sayohat</p>
                        </div>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Jonli Flamenko Shousi</p>
                        </div>
                    </div>
                </div>

                <!-- 2 -->
                <div class="w-[280px] sm:w-[289px] bg-white pb-10">
                    <div>
                        <img src="../images/2.jpg" alt="error" class="w-full h-[163px] object-cover" />
                    </div>
                    <div class="w-[90%] mx-auto flex flex-col gap-3 mt-5">
                        <h1 class="text-[#0277BD] font-bold text-lg md:text-xl my-2">
                            Venetsiya tur
                        </h1>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Murano, Burano va Torcello</p>
                        </div>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>St Markning bazilika Safari</p>
                        </div>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Katta Kanal Qayig'iga Sayohat</p>
                        </div>
                    </div>
                </div>

                <!-- 3 -->
                <div class="w-[280px] sm:w-[289px] bg-white pb-10">
                    <div>
                        <img src="../images/1.jpg" alt="error" class="w-full h-[163px] object-cover" />
                    </div>
                    <div class="w-[90%] mx-auto flex flex-col gap-3 mt-5">
                        <h1 class="text-[#0277BD] font-bold text-lg md:text-xl my-2">
                            Ajoyib Sharqiy Yevropa
                        </h1>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Benilux Frantsiyaga sayohat</p>
                        </div>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Italiyaning byudjet Safari</p>
                        </div>
                        <div class="flex items-center gap-2 text-[#0000008a] text-sm md:text-base">
                            <i class="fa-solid fa-check text-sm"></i>
                            <p>Ozarbayjon To'liq Yuklandi</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup></script>
<style scoped></style>
