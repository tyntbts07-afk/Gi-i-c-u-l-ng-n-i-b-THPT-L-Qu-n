<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Giải cầu lông nội bộ trường THPT Lê Quý Đôn</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        lqd: {
                            red: '#dc2626',
                            darkRed: '#991b1b',
                            black: '#0f0f10',
                            charcoal: '#1c1c1e',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Hiệu ứng thẻ chọn hạng mục radio */
        .category-card input:checked + div {
            border-color: #dc2626;
            background-color: #fef2f2;
            box-shadow: 0 6px 16px -4px rgba(220, 38, 38, 0.2);
        }
        .category-card input:checked + div .check-circle {
            background-color: #dc2626;
            border-color: #dc2626;
        }
        .category-card input:checked + div .check-circle svg {
            opacity: 1;
            transform: scale(1);
        }
        /* Họa tiết chấm thể thao trên nền tối */
        .sport-grid-bg {
            background-image: radial-gradient(rgba(255, 255, 255, 0.12) 1px, transparent 1px);
            background-size: 22px 22px;
        }
        @keyframes fadeSlideUp {
            from {
                opacity: 0;
                transform: translateY(14px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .animate-panel {
            animation: fadeSlideUp 0.3s ease-out forwards;
        }
    </style>
</head>
<body class="bg-neutral-100 text-neutral-900 antialiased min-h-screen flex flex-col">

    <!-- Header / Hero Banner -->
    <header class="relative bg-gradient-to-br from-neutral-950 via-neutral-900 to-red-900 text-white overflow-hidden border-b-4 border-red-600">
        <div class="absolute inset-0 sport-grid-bg opacity-60 pointer-events-none"></div>
        <!-- Dải ánh sáng đỏ thể thao -->
        <div class="absolute -top-24 -right-24 w-72 h-72 rounded-full bg-red-600/25 blur-3xl pointer-events-none"></div>
        <div class="absolute -bottom-24 -left-24 w-72 h-72 rounded-full bg-red-700/20 blur-3xl pointer-events-none"></div>

        <div class="relative max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-11 flex flex-col items-center text-center">
            <!-- Logo Container -->
            <div class="w-28 h-28 sm:w-32 sm:h-32 rounded-full bg-white p-1.5 shadow-2xl shadow-red-950/60 ring-4 ring-red-600/80 mb-4 flex items-center justify-center overflow-hidden">
                <img
                    id="clubLogo"
                    src="957929402_4878100979076767_5749412827982490331_n_2.jpg"
                    alt="Logo CLB Cầu lông Lê Quý Đôn"
                    class="w-full h-full object-contain rounded-full"
                    onerror="handleLogoError(this)"
                >
                <!-- Fallback SVG Logo hiển thị nếu file ảnh chưa có trong cùng thư mục -->
                <div id="logoFallback" class="hidden w-full h-full rounded-full bg-gradient-to-br from-neutral-900 to-red-700 flex flex-col items-center justify-center text-white p-2">
                    <svg class="w-10 h-10 text-red-400" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                        <path d="M12 2c-1.1 0-2 .9-2 2 0 .55.22 1.05.59 1.41L5.2 14.8l1.73 1 5.07-8.78 5.07 8.78 1.73-1-5.39-9.39c.37-.36.59-.86.59-1.41 0-1.1-.9-2-2-2zm-7.5 15l1.5 5h12l1.5-5h-15z"/>
                    </svg>
                    <span class="text-xs font-black tracking-wider mt-0.5">LQD</span>
                    <span class="text-[8px] font-bold uppercase tracking-widest text-red-200">Badminton</span>
                </div>
            </div>

            <div class="inline-flex items-center gap-2 bg-red-600/90 text-white rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider mb-3 shadow">
                <span aria-hidden="true">🏸</span>
                <span>Lê Quý Đôn Badminton Club</span>
            </div>

            <h1 class="text-2xl sm:text-4xl lg:text-[42px] font-black tracking-tight leading-tight">
                Giải cầu lông nội bộ<br class="hidden sm:inline"> trường THPT Lê Quý Đôn
            </h1>
            <p class="mt-2.5 text-neutral-300 text-sm sm:text-base max-w-2xl">
                Đam mê bùng cháy – Kết nối tinh thần thể thao. Hoàn thành đăng ký và thanh toán lệ phí trực tuyến nhanh chóng.
            </p>
        </div>
    </header>

    <!-- Main Container -->
    <main class="flex-1 max-w-3xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

        <!-- Step Indicator (2 bước) -->
        <div id="stepIndicator" class="mb-6 sm:mb-8">
            <div class="flex items-center justify-center max-w-md mx-auto">
                <!-- Step 1 -->
                <div class="flex items-center gap-2.5 shrink-0">
                    <div id="step1Circle" class="w-9 h-9 rounded-full bg-red-600 text-white font-extrabold text-sm flex items-center justify-center shadow-md shadow-red-600/30 transition">
                        1
                    </div>
                    <div class="text-left">
                        <p class="text-[11px] font-semibold uppercase tracking-wider text-neutral-500">Bước 1</p>
                        <p id="step1Label" class="text-sm font-bold text-neutral-900">Đăng ký thông tin</p>
                    </div>
                </div>

                <!-- Connector line -->
                <div class="flex-1 h-1 mx-3 sm:mx-5 rounded-full bg-neutral-300 overflow-hidden">
                    <div id="stepConnector" class="h-full bg-red-600 w-0 transition-all duration-300"></div>
                </div>

                <!-- Step 2 -->
                <div class="flex items-center gap-2.5 shrink-0">
                    <div id="step2Circle" class="w-9 h-9 rounded-full bg-neutral-200 text-neutral-500 font-extrabold text-sm flex items-center justify-center transition">
                        2
                    </div>
                    <div class="text-left">
                        <p class="text-[11px] font-semibold uppercase tracking-wider text-neutral-500">Bước 2</p>
                        <p id="step2Label" class="text-sm font-bold text-neutral-400">Thanh toán lệ phí</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Card Wrapper -->
        <div class="bg-white rounded-2xl shadow-xl shadow-neutral-300/60 border border-neutral-200 overflow-hidden">

            <!-- ================= BƯỚC 1: FORM ĐĂNG KÝ ================= -->
            <section id="step1Panel" class="animate-panel">
                <div class="px-6 sm:px-8 py-5 border-b border-neutral-200 bg-neutral-50 flex items-center justify-between flex-wrap gap-3">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-red-600 text-white flex items-center justify-center shrink-0 shadow-sm">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                            </svg>
                        </div>
                        <div>
                            <h2 class="text-lg sm:text-xl font-extrabold text-neutral-900">Thông tin vận động viên</h2>
                            <p class="text-xs sm:text-sm text-neutral-500">Vui lòng điền chính xác các mục có dấu <span class="text-red-600 font-bold">*</span></p>
                        </div>
                    </div>
                    <span class="inline-flex items-center gap-1.5 text-xs font-bold px-3 py-1 rounded-full bg-red-50 text-red-700 border border-red-200">
                        <span class="w-2 h-2 rounded-full bg-red-600 animate-pulse"></span>
                        Đang mở đăng ký
                    </span>
                </div>

                <form id="registrationForm" novalidate class="p-6 sm:p-8 space-y-6">
                    <!-- Họ tên & Số điện thoại -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                        <div>
                            <label for="fullName" class="block text-sm font-bold text-neutral-800 mb-1.5">
                                Họ và tên <span class="text-red-600">*</span>
                            </label>
                            <input
                                type="text"
                                id="fullName"
                                name="fullName"
                                placeholder="Ví dụ: Nguyễn Văn An"
                                class="w-full px-4 py-2.5 rounded-xl border border-neutral-300 bg-white text-neutral-900 placeholder-neutral-400 focus:outline-none focus:ring-2 focus:ring-red-500/25 focus:border-red-600 transition"
                            >
                            <p id="fullNameError" class="hidden mt-1.5 text-xs font-semibold text-red-600"></p>
                        </div>

                        <div>
                            <label for="phone" class="block text-sm font-bold text-neutral-800 mb-1.5">
                                Số điện thoại <span class="text-red-600">*</span>
                            </label>
                            <input
                                type="tel"
                                id="phone"
                                name="phone"
                                placeholder="Ví dụ: 0912345678"
                                class="w-full px-4 py-2.5 rounded-xl border border-neutral-300 bg-white text-neutral-900 placeholder-neutral-400 focus:outline-none focus:ring-2 focus:ring-red-500/25 focus:border-red-600 transition"
                            >
                            <p id="phoneError" class="hidden mt-1.5 text-xs font-semibold text-red-600"></p>
                        </div>
                    </div>

                    <!-- Ngày sinh & Đơn vị/Lớp -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                        <div>
                            <label for="dob" class="block text-sm font-bold text-neutral-800 mb-1.5">
                                Ngày sinh <span class="text-red-600">*</span>
                            </label>
                            <input
                                type="date"
                                id="dob"
                                name="dob"
                                class="w-full px-4 py-2.5 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-none focus:ring-2 focus:ring-red-500/25 focus:border-red-600 transition"
                            >
                            <p id="dobError" class="hidden mt-1.5 text-xs font-semibold text-red-600"></p>
                        </div>

                        <div>
                            <label for="unit" class="block text-sm font-bold text-neutral-800 mb-1.5">
                                Đơn vị / Lớp <span class="text-red-600">*</span>
                            </label>
                            <input
                                type="text"
                                id="unit"
                                name="unit"
                                placeholder="Ví dụ: 12A1, 11A2, Giáo viên..."
                                class="w-full px-4 py-2.5 rounded-xl border border-neutral-300 bg-white text-neutral-900 placeholder-neutral-400 focus:outline-none focus:ring-2 focus:ring-red-500/25 focus:border-red-600 transition"
                            >
                            <p id="unitError" class="hidden mt-1.5 text-xs font-semibold text-red-600"></p>
                        </div>
                    </div>

                    <!-- Hạng mục đăng kí (Chọn 1 trong 3) -->
                    <div>
                        <label class="block text-sm font-bold text-neutral-800 mb-1">
                            Hạng mục đăng kí <span class="text-red-600">*</span>
                        </label>
                        <p class="text-xs text-neutral-500 mb-3">Chọn duy nhất 1 trong 3 hạng mục thi đấu dưới đây.</p>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5" role="radiogroup" aria-label="Hạng mục đăng kí">
                            <!-- Option 1 -->
                            <label class="category-card cursor-pointer">
                                <input type="radio" name="category" value="Đôi nam phong trào" data-fee="150000" class="sr-only">
                                <div class="h-full p-4 rounded-xl border-2 border-neutral-200 bg-white hover:border-red-300 transition flex flex-col justify-between gap-3">
                                    <div class="flex items-start justify-between">
                                        <span class="w-9 h-9 rounded-lg bg-neutral-900 text-white flex items-center justify-center text-lg" aria-hidden="true">🏸</span>
                                        <span class="check-circle w-5 h-5 rounded-full border-2 border-neutral-300 flex items-center justify-center transition">
                                            <svg class="w-3 h-3 text-white opacity-0 scale-50 transition" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                                            </svg>
                                        </span>
                                    </div>
                                    <div>
                                        <h3 class="font-extrabold text-neutral-900 text-sm">Đôi nam phong trào</h3>
                                        <p class="text-xs text-neutral-500 mt-0.5">Giao lưu, rèn luyện</p>
                                    </div>
                                    <div class="pt-2 border-t border-neutral-100">
                                        <span class="text-sm font-black text-red-600">150.000đ</span>
                                    </div>
                                </div>
                            </label>

                            <!-- Option 2 -->
                            <label class="category-card cursor-pointer">
                                <input type="radio" name="category" value="Đôi nam nữ phong trào" data-fee="150000" class="sr-only">
                                <div class="h-full p-4 rounded-xl border-2 border-neutral-200 bg-white hover:border-red-300 transition flex flex-col justify-between gap-3">
                                    <div class="flex items-start justify-between">
                                        <span class="w-9 h-9 rounded-lg bg-neutral-900 text-white flex items-center justify-center text-lg" aria-hidden="true">🤝</span>
                                        <span class="check-circle w-5 h-5 rounded-full border-2 border-neutral-300 flex items-center justify-center transition">
                                            <svg class="w-3 h-3 text-white opacity-0 scale-50 transition" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                                            </svg>
                                        </span>
                                    </div>
                                    <div>
                                        <h3 class="font-extrabold text-neutral-900 text-sm">Đôi nam nữ phong trào</h3>
                                        <p class="text-xs text-neutral-500 mt-0.5">Phối hợp đồng đội</p>
                                    </div>
                                    <div class="pt-2 border-t border-neutral-100">
                                        <span class="text-sm font-black text-red-600">150.000đ</span>
                                    </div>
                                </div>
                            </label>

                            <!-- Option 3 -->
                            <label class="category-card cursor-pointer">
                                <input type="radio" name="category" value="Đôi nam nâng cao" data-fee="200000" class="sr-only">
                                <div class="h-full p-4 rounded-xl border-2 border-neutral-200 bg-white hover:border-red-300 transition flex flex-col justify-between gap-3">
                                    <div class="flex items-start justify-between">
                                        <span class="w-9 h-9 rounded-lg bg-red-600 text-white flex items-center justify-center text-lg" aria-hidden="true">🏆</span>
                                        <span class="check-circle w-5 h-5 rounded-full border-2 border-neutral-300 flex items-center justify-center transition">
                                            <svg class="w-3 h-3 text-white opacity-0 scale-50 transition" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                                            </svg>
                                        </span>
                                    </div>
                                    <div>
                                        <h3 class="font-extrabold text-neutral-900 text-sm">Đôi nam nâng cao</h3>
                                        <p class="text-xs text-neutral-500 mt-0.5">Trình độ cao, tranh tài</p>
                                    </div>
                                    <div class="pt-2 border-t border-neutral-100">
                                        <span class="text-sm font-black text-red-600">200.000đ</span>
                                    </div>
                                </div>
                            </label>
                        </div>
                        <p id="categoryError" class="hidden mt-2 text-xs font-semibold text-red-600"></p>
                    </div>

                    <!-- Trình độ -->
                    <div>
                        <label for="skillLevel" class="block text-sm font-bold text-neutral-800 mb-1.5">
                            Trình độ <span class="text-red-600">*</span>
                        </label>
                        <select
                            id="skillLevel"
                            name="skillLevel"
                            class="w-full px-4 py-2.5 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-none focus:ring-2 focus:ring-red-500/25 focus:border-red-600 transition cursor-pointer"
                        >
                            <option value="" disabled selected>-- Chọn trình độ hiện tại --</option>
                            <option value="Mới chơi / Phong trào">Mới chơi / Phong trào</option>
                            <option value="Khá">Khá</option>
                            <option value="Nâng cao">Nâng cao</option>
                        </select>
                        <p id="skillLevelError" class="hidden mt-1.5 text-xs font-semibold text-red-600"></p>
                    </div>

                    <!-- Submit Button -->
                    <div class="pt-2">
                        <button
                            type="submit"
                            class="w-full sm:w-auto sm:min-w-[260px] mx-auto flex items-center justify-center gap-2 bg-gradient-to-r from-red-600 to-neutral-900 hover:from-red-700 hover:to-black active:scale-[0.99] text-white font-extrabold py-3.5 px-8 rounded-xl shadow-lg shadow-red-600/25 transition cursor-pointer"
                        >
                            <span>Xác nhận đăng kí</span>
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                            </svg>
                        </button>
                    </div>
                </form>
            </section>

            <!-- ================= BƯỚC 2: TRANG THANH TOÁN ================= -->
            <section id="step2Panel" class="hidden animate-panel">
                <div class="px-6 sm:px-8 py-5 border-b border-neutral-200 bg-neutral-900 text-white flex items-center justify-between flex-wrap gap-3">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-red-600 text-white flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z"/>
                            </svg>
                        </div>
                        <div>
                            <h2 class="text-lg sm:text-xl font-extrabold">Thanh toán lệ phí thi đấu</h2>
                            <p class="text-xs sm:text-sm text-neutral-300">Quét mã QR hoặc chuyển khoản theo đúng nội dung bên dưới</p>
                        </div>
                    </div>
                    <span id="orderCodeBadge" class="text-xs font-mono font-bold px-3 py-1 rounded-full bg-white/10 border border-white/20 text-red-300"></span>
                </div>

                <div class="p-6 sm:p-8 space-y-6">
                    <!-- Layout 2 cột trên desktop: QR & Thông tin thanh toán -->
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-start">
                        <!-- Cột trái: Mã QR -->
                        <div class="md:col-span-5 flex flex-col items-center bg-neutral-50 border border-neutral-200 rounded-2xl p-5 text-center">
                            <p class="text-xs font-bold uppercase tracking-wider text-neutral-500 mb-3">Mã QR VietQR tự động</p>
                            <div class="bg-white p-3 rounded-xl border border-neutral-200 shadow-sm w-56 h-56 flex items-center justify-center">
                                <img
                                    id="qrImage"
                                    src=""
                                    alt="Mã QR thanh toán lệ phí"
                                    class="w-full h-full object-contain rounded-lg"
                                    onerror="handleQrError()"
                                >
                                <!-- Fallback nếu mất mạng khi gọi VietQR API -->
                                <div id="qrFallback" class="hidden text-center p-3">
                                    <p class="text-xs font-bold text-red-600 mb-1">Không tải được ảnh QR</p>
                                    <p class="text-[11px] text-neutral-500">Vui lòng chuyển khoản thủ công theo số tài khoản bên cạnh.</p>
                                </div>
                            </div>
                            <p class="text-xs text-neutral-500 mt-3">
                                Mở ứng dụng Ngân hàng / Ví điện tử bất kỳ để quét mã
                            </p>
                        </div>

                        <!-- Cột phải: Số tiền, Nội dung CK & Ngân hàng -->
                        <div class="md:col-span-7 space-y-4">
                            <!-- Số tiền nổi bật -->
                            <div class="bg-red-50 border border-red-200 rounded-xl p-4 flex items-center justify-between gap-3">
                                <div>
                                    <p class="text-xs font-bold uppercase tracking-wider text-red-700">Số tiền cần thanh toán</p>
                                    <p id="payAmountDisplay" class="text-2xl sm:text-3xl font-black text-red-600 mt-0.5">0đ</p>
                                </div>
                                <span id="payCategoryBadge" class="text-xs font-bold bg-red-600 text-white px-3 py-1 rounded-full text-right"></span>
                            </div>

                            <!-- Nội dung chuyển khoản + Nút sao chép -->
                            <div class="bg-neutral-900 text-white rounded-xl p-4">
                                <div class="flex items-center justify-between gap-2 mb-1.5">
                                    <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Nội dung chuyển khoản (Bắt buộc)</p>
                                    <span id="copyToast" class="hidden text-[11px] font-bold text-emerald-400">Đã sao chép ✓</span>
                                </div>
                                <div class="flex items-center justify-between gap-3 bg-white/10 rounded-lg px-3.5 py-2.5 border border-white/15">
                                    <span id="transferContent" class="font-mono font-bold text-sm sm:text-base text-white break-all"></span>
                                    <button
                                        type="button"
                                        id="copyContentBtn"
                                        class="shrink-0 inline-flex items-center gap-1.5 bg-red-600 hover:bg-red-700 active:scale-95 text-white text-xs font-bold px-3 py-1.5 rounded-lg transition cursor-pointer"
                                    >
                                        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/>
                                        </svg>
                                        <span>Sao chép</span>
                                    </button>
                                </div>
                            </div>

                            <!-- Thông tin ngân hàng -->
                            <div class="bg-neutral-50 rounded-xl border border-neutral-200 p-4 space-y-2 text-sm">
                                <div class="flex justify-between gap-4 border-b border-neutral-200/70 pb-2">
                                    <span class="text-neutral-500">Ngân hàng</span>
                                    <span id="bankNameDisplay" class="font-bold text-neutral-900 text-right"></span>
                                </div>
                                <div class="flex justify-between gap-4 border-b border-neutral-200/70 pb-2">
                                    <span class="text-neutral-500">Số tài khoản</span>
                                    <span class="inline-flex items-center gap-2">
                                        <span id="bankAccountDisplay" class="font-mono font-bold text-neutral-900"></span>
                                        <button type="button" id="copyAccountBtn" class="text-[11px] font-bold text-red-600 hover:underline cursor-pointer">Sao chép</button>
                                    </span>
                                </div>
                                <div class="flex justify-between gap-4">
                                    <span class="text-neutral-500">Chủ tài khoản</span>
                                    <span id="bankOwnerDisplay" class="font-bold text-neutral-900 text-right uppercase"></span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Tóm tắt thông tin vận động viên -->
                    <div class="bg-neutral-50 border border-neutral-200 rounded-xl p-5">
                        <h3 class="text-sm font-extrabold text-neutral-900 uppercase tracking-wider mb-3">Tóm tắt thông tin đăng ký</h3>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-8 gap-y-2 text-sm">
                            <div class="flex justify-between py-1 border-b border-neutral-200/70">
                                <span class="text-neutral-500">Họ và tên:</span>
                                <span id="sumName" class="font-bold text-neutral-900 text-right"></span>
                            </div>
                            <div class="flex justify-between py-1 border-b border-neutral-200/70">
                                <span class="text-neutral-500">Số điện thoại:</span>
                                <span id="sumPhone" class="font-semibold text-neutral-900 text-right"></span>
                            </div>
                            <div class="flex justify-between py-1 border-b border-neutral-200/70">
                                <span class="text-neutral-500">Ngày sinh:</span>
                                <span id="sumDob" class="font-semibold text-neutral-900 text-right"></span>
                            </div>
                            <div class="flex justify-between py-1 border-b border-neutral-200/70">
                                <span class="text-neutral-500">Đơn vị / Lớp:</span>
                                <span id="sumUnit" class="font-bold text-neutral-900 text-right"></span>
                            </div>
                            <div class="flex justify-between py-1 border-b border-neutral-200/70 sm:border-b-0">
                                <span class="text-neutral-500">Hạng mục:</span>
                                <span id="sumCategory" class="font-bold text-red-600 text-right"></span>
                            </div>
                            <div class="flex justify-between py-1">
                                <span class="text-neutral-500">Trình độ:</span>
                                <span id="sumSkill" class="font-semibold text-neutral-900 text-right"></span>
                            </div>
                        </div>
                    </div>

                    <!-- Nút điều hướng Bước 2 -->
                    <div class="flex flex-col-reverse sm:flex-row items-center justify-between gap-3 pt-2">
                        <button
                            type="button"
                            id="backToStep1Btn"
                            class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl border-2 border-neutral-300 text-neutral-800 font-bold text-sm hover:bg-neutral-100 transition cursor-pointer"
                        >
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M11 17l-5-5m0 0l5-5m-5 5h12"/>
                            </svg>
                            <span>Quay lại chỉnh sửa thông tin</span>
                        </button>

                        <button
                            type="button"
                            id="completePaymentBtn"
                            class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-red-600 hover:bg-red-700 active:scale-[0.99] text-white font-extrabold text-sm px-8 py-3.5 rounded-xl shadow-lg shadow-red-600/25 transition cursor-pointer"
                        >
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                            </svg>
                            <span>Hoàn tất / Đã chuyển khoản</span>
                        </button>
                    </div>
                </div>
            </section>

            <!-- ================= MÀN HÌNH HOÀN TẤT ================= -->
            <section id="successPanel" class="hidden animate-panel p-8 sm:p-12 text-center">
                <div class="w-20 h-20 mx-auto rounded-full bg-red-600 text-white flex items-center justify-center shadow-xl shadow-red-600/30 mb-5">
                    <svg class="w-10 h-10" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                    </svg>
                </div>
                <h2 class="text-2xl sm:text-3xl font-black text-neutral-900">Đăng ký thành công!</h2>
                <p class="text-neutral-600 mt-2 max-w-md mx-auto text-sm sm:text-base">
                    Cảm ơn bạn đã đăng ký tham gia <strong class="text-neutral-900">Giải cầu lông nội bộ trường THPT Lê Quý Đôn</strong>. Ban Tổ Chức sẽ kiểm tra giao dịch và liên hệ qua số điện thoại của bạn.
                </p>

                <div class="mt-6 inline-block bg-neutral-900 text-white rounded-xl px-6 py-3.5 shadow">
                    <p class="text-[11px] uppercase tracking-widest text-neutral-400">Mã đơn đăng ký của bạn</p>
                    <p id="finalOrderCode" class="text-xl font-mono font-black text-red-400 tracking-wider mt-0.5"></p>
                </div>

                <div class="mt-8">
                    <button
                        type="button"
                        id="registerAnotherBtn"
                        class="inline-flex items-center justify-center gap-2 bg-neutral-900 hover:bg-black text-white font-bold text-sm px-7 py-3 rounded-xl transition cursor-pointer"
                    >
                        <span>Đăng ký thêm vận động viên khác</span>
                    </button>
                </div>
            </section>
        </div>

        <!-- Footer -->
        <footer class="text-center text-xs text-neutral-500 mt-6">
            © 2026 CLB Cầu lông trường THPT Lê Quý Đôn. Chúc các vận động viên thi đấu hết mình và fair-play!
        </footer>
    </main>

    <script>
        /* =========================================================
           CẤU HÌNH TÀI KHOẢN NGÂN HÀNG MẪU (BẠN CÓ THỂ SỬA TẠI ĐÂY)
           Mã ngân hàng (BANK_ID) theo chuẩn VietQR: MB, VCB, TCB, ACB, BIDV, VTB...
           ========================================================= */
        const BANK_CONFIG = {
            BANK_ID: 'MB',
            BANK_NAME: 'MB Bank (Ngân hàng Quân Đội)',
            ACCOUNT_NO: '0987654321',
            ACCOUNT_NAME: 'CLB CAU LONG LE QUY DON',
            TEMPLATE: 'compact2'
        };

        // Tham chiếu các phần tử giao diện
        const step1Panel = document.getElementById('step1Panel');
        const step2Panel = document.getElementById('step2Panel');
        const successPanel = document.getElementById('successPanel');
        const step1Circle = document.getElementById('step1Circle');
        const step2Circle = document.getElementById('step2Circle');
        const step2Label = document.getElementById('step2Label');
        const stepConnector = document.getElementById('stepConnector');
        const form = document.getElementById('registrationForm');

        let currentOrderCode = '';

        // Xử lý fallback nếu chưa có file ảnh logo trong thư mục
        function handleLogoError(img) {
            img.classList.add('hidden');
            document.getElementById('logoFallback').classList.remove('hidden');
        }

        // Xử lý fallback nếu không tải được ảnh mã QR
        function handleQrError() {
            document.getElementById('qrImage').classList.add('hidden');
            document.getElementById('qrFallback').classList.remove('hidden');
        }

        // Định dạng tiền tệ VNĐ
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + 'đ';
        }

        // Định dạng ngày từ YYYY-MM-DD sang DD/MM/YYYY
        function formatDateVN(dateStr) {
            if (!dateStr) return '';
            const [y, m, d] = dateStr.split('-');
            return `${d}/${m}/${y}`;
        }

        // Tạo mã đơn ngắn ngẫu nhiên
        function generateOrderCode() {
            const rand = Math.floor(1000 + Math.random() * 9000);
            return `LQD-${rand}`;
        }

        // Hiển thị / xóa lỗi cho trường nhập liệu
        function setError(id, message) {
            const errorEl = document.getElementById(id + 'Error');
            const inputEl = document.getElementById(id);
            if (!errorEl) return;

            if (message) {
                errorEl.textContent = message;
                errorEl.classList.remove('hidden');
                if (inputEl) inputEl.classList.add('border-red-500', 'bg-red-50/40');
            } else {
                errorEl.textContent = '';
                errorEl.classList.add('hidden');
                if (inputEl) inputEl.classList.remove('border-red-500', 'bg-red-50/40');
            }
        }

        // Cập nhật thanh tiến trình (Step Indicator)
        function setStepUI(step) {
            if (step === 1) {
                step1Circle.className = 'w-9 h-9 rounded-full bg-red-600 text-white font-extrabold text-sm flex items-center justify-center shadow-md shadow-red-600/30 transition';
                step1Circle.textContent = '1';
                stepConnector.style.width = '0%';
                step2Circle.className = 'w-9 h-9 rounded-full bg-neutral-200 text-neutral-500 font-extrabold text-sm flex items-center justify-center transition';
                step2Label.className = 'text-sm font-bold text-neutral-400';
            } else if (step === 2) {
                step1Circle.className = 'w-9 h-9 rounded-full bg-neutral-900 text-white font-extrabold text-sm flex items-center justify-center transition';
                step1Circle.textContent = '✓';
                stepConnector.style.width = '100%';
                step2Circle.className = 'w-9 h-9 rounded-full bg-red-600 text-white font-extrabold text-sm flex items-center justify-center shadow-md shadow-red-600/30 transition';
                step2Label.className = 'text-sm font-bold text-neutral-900';
            }
        }

        // Hàm sao chép văn bản tương thích tốt trong iframe
        function copyText(text, toastEl) {
            const tempInput = document.createElement('textarea');
            tempInput.value = text;
            tempInput.style.position = 'fixed';
            tempInput.style.opacity = '0';
            document.body.appendChild(tempInput);
            tempInput.select();
            try {
                document.execCommand('copy');
                if (toastEl) {
                    toastEl.classList.remove('hidden');
                    setTimeout(() => toastEl.classList.add('hidden'), 2000);
                }
            } catch (err) {
                console.error('Không thể sao chép:', err);
            }
            document.body.removeChild(tempInput);
        }

        // Hiển thị thông tin ngân hàng mặc định
        document.getElementById('bankNameDisplay').textContent = BANK_CONFIG.BANK_NAME;
        document.getElementById('bankAccountDisplay').textContent = BANK_CONFIG.ACCOUNT_NO;
        document.getElementById('bankOwnerDisplay').textContent = BANK_CONFIG.ACCOUNT_NAME;

        // Xử lý submit form Bước 1 -> chuyển sang Bước 2
        form.addEventListener('submit', function (e) {
            e.preventDefault();
            let isValid = true;

            const fullName = document.getElementById('fullName').value.trim();
            const phone = document.getElementById('phone').value.trim();
            const dob = document.getElementById('dob').value;
            const unit = document.getElementById('unit').value.trim();
            const categoryEl = document.querySelector('input[name="category"]:checked');
            const skillLevel = document.getElementById('skillLevel').value;

            if (fullName.length < 2) {
                setError('fullName', 'Vui lòng nhập họ và tên đầy đủ.');
                isValid = false;
            } else {
                setError('fullName', '');
            }

            const cleanPhone = phone.replace(/\s+/g, '');
            const vnPhoneRegex = /^(0|\+84)[0-9]{8,10}$/;
            if (!cleanPhone) {
                setError('phone', 'Vui lòng nhập số điện thoại.');
                isValid = false;
            } else if (!vnPhoneRegex.test(cleanPhone)) {
                setError('phone', 'Số điện thoại không đúng định dạng Việt Nam.');
                isValid = false;
            } else {
                setError('phone', '');
            }

            if (!dob) {
                setError('dob', 'Vui lòng chọn ngày sinh.');
                isValid = false;
            } else {
                setError('dob', '');
            }

            if (!unit) {
                setError('unit', 'Vui lòng nhập đơn vị hoặc lớp.');
                isValid = false;
            } else {
                setError('unit', '');
            }

            if (!categoryEl) {
                setError('category', 'Vui lòng chọn 1 trong 3 hạng mục thi đấu.');
                isValid = false;
            } else {
                setError('category', '');
            }

            if (!skillLevel) {
                setError('skillLevel', 'Vui lòng chọn trình độ.');
                isValid = false;
            } else {
                setError('skillLevel', '');
            }

            if (!isValid) return;

            // Tính lệ phí & tạo nội dung chuyển khoản theo đúng yêu cầu: "[Họ và tên] [Đơn vị/Lớp]"
            const categoryName = categoryEl.value;
            const feeAmount = Number(categoryEl.dataset.fee);
            const transferContent = `${fullName} ${unit}`;
            currentOrderCode = generateOrderCode();

            // Cập nhật thông tin lên trang Thanh toán (Bước 2)
            document.getElementById('orderCodeBadge').textContent = `Mã đơn: ${currentOrderCode}`;
            document.getElementById('payAmountDisplay').textContent = formatVND(feeAmount);
            document.getElementById('payCategoryBadge').textContent = categoryName;
            document.getElementById('transferContent').textContent = transferContent;

            document.getElementById('sumName').textContent = fullName;
            document.getElementById('sumPhone').textContent = cleanPhone;
            document.getElementById('sumDob').textContent = formatDateVN(dob);
            document.getElementById('sumUnit').textContent = unit;
            document.getElementById('sumCategory').textContent = categoryName;
            document.getElementById('sumSkill').textContent = skillLevel;

            // Tạo URL mã QR VietQR tự động
            const qrImg = document.getElementById('qrImage');
            const qrFallback = document.getElementById('qrFallback');
            qrImg.classList.remove('hidden');
            qrFallback.classList.add('hidden');
            qrImg.src = `https://img.vietqr.io/image/${BANK_CONFIG.BANK_ID}-${BANK_CONFIG.ACCOUNT_NO}-${BANK_CONFIG.TEMPLATE}.png?amount=${feeAmount}&addInfo=${encodeURIComponent(transferContent)}&accountName=${encodeURIComponent(BANK_CONFIG.ACCOUNT_NAME)}`;

            // Chuyển sang Bước 2
            step1Panel.classList.add('hidden');
            successPanel.classList.add('hidden');
            step2Panel.classList.remove('hidden');
            setStepUI(2);
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Sao chép nội dung chuyển khoản
        document.getElementById('copyContentBtn').addEventListener('click', function () {
            const content = document.getElementById('transferContent').textContent;
            copyText(content, document.getElementById('copyToast'));
        });

        // Sao chép số tài khoản
        document.getElementById('copyAccountBtn').addEventListener('click', function () {
            const btn = this;
            copyText(BANK_CONFIG.ACCOUNT_NO);
            btn.textContent = 'Đã chép';
            setTimeout(() => { btn.textContent = 'Sao chép'; }, 1800);
        });

        // Quay lại Bước 1 chỉnh sửa
        document.getElementById('backToStep1Btn').addEventListener('click', function () {
            step2Panel.classList.add('hidden');
            step1Panel.classList.remove('hidden');
            setStepUI(1);
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Hoàn tất / Đã chuyển khoản
        document.getElementById('completePaymentBtn').addEventListener('click', function () {
            document.getElementById('finalOrderCode').textContent = currentOrderCode;
            step2Panel.classList.add('hidden');
            successPanel.classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Đăng ký thêm vận động viên khác
        document.getElementById('registerAnotherBtn').addEventListener('click', function () {
            form.reset();
            ['fullName', 'phone', 'dob', 'unit', 'category', 'skillLevel'].forEach(id => setError(id, ''));
            successPanel.classList.add('hidden');
            step1Panel.classList.remove('hidden');
            setStepUI(1);
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Tự động xóa báo lỗi khi chọn hạng mục
        document.querySelectorAll('input[name="category"]').forEach(radio => {
            radio.addEventListener('change', () => setError('category', ''));
        });
    </script>
</body>
</html>
