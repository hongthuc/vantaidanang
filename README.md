<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Vận Tải Đà Nẵng - Thuê Xe Tải, Chuyển Trọ, Chuyển Nhà Trọn Gói | vantaidanang.com</title>
    <meta name="description" content="Dịch vụ vận tải Đà Nẵng uy tín: Thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng, bốc xếp. Hotline: 0974.777.076">

    <!-- Thumbnail & Meta Chia Sẻ Link (Lấy Logo Trang Web) -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy=w512">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vantaidanang.com/">
    <meta property="og:site_name" content="Vận Tải Đà Nẵng - vantaidanang.com">
    <meta property="og:title" content="Vận Tải Đà Nẵng - Dịch Vụ Xe Tải & Chuyển Nhà Trọn Gói | vantaidanang.com">
    <meta property="og:description" content="Thuê xe tải chở đồ, chuyển trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng tại Đà Nẵng. Liên hệ 0974.777.076.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy=w1000">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Vận Tải Đà Nẵng - vantaidanang.com">
    <meta name="twitter:description" content="Thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển nhà giá rẻ Đà Nẵng. Hotline: 0974.777.076">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy=w1000">

    <!-- Fonts & Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B3D91',   /* Xanh dương đậm chủ đạo chuẩn logo vận tải */
                            dark: '#07275E',      /* Xanh navy đậm cho nền banner & footer */
                            light: '#EBF2FC',     /* Nền xanh nhạt nhẹ nhàng */
                            accent: '#E65100',    /* Cam đỏ nổi bật cho giá sale & nút CTA */
                            accentHover: '#BF360C'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền tuyệt đối và không lệch sang phải trên mọi màn hình */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            color: #2b2b2b;
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Tiêu đề mục chuẩn Flatsome UX Builder (Đường kẻ 2 bên) */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 18px;
        }
        .flatsome-section-title::before,
        .flatsome-section-title::after {
            content: "";
            flex: 1;
            height: 2px;
            background-color: #e5e7eb;
        }
        .flatsome-section-title span {
            font-size: 16px;
            font-weight: 700;
            text-transform: uppercase;
            color: #0B3D91;
            letter-spacing: 0.02em;
            text-align: center;
        }
        @media (min-width: 768px) {
            .flatsome-section-title span {
                font-size: 19px;
            }
        }

        /* Dropdown Desktop mượt mà chuẩn Flatsome */
        .desktop-nav-item {
            position: relative;
        }
        .desktop-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }
        .desktop-nav-item:hover .desktop-dropdown,
        .desktop-nav-item.open .desktop-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Kích thước tỷ lệ Banner: 300x250 trên điện thoại, 1920x1000 trên máy tính */
        .banner-viewport {
            width: 100%;
            position: relative;
            overflow: hidden;
            aspect-ratio: 300 / 250;
            background-color: #07275E;
        }
        @media (min-width: 768px) {
            .banner-viewport {
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Trượt slide mượt mà */
        .banner-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .banner-slide {
            width: 50%;
            height: 100%;
            flex-shrink: 0;
            position: relative;
            overflow: hidden;
        }

        /* Card sản phẩm chuẩn Flatsome */
        .flatsome-product-card {
            background: #ffffff;
            border: 1px solid #ececec;
            transition: box-shadow 0.2s ease, transform 0.2s ease;
        }
        .flatsome-product-card:hover {
            box-shadow: 0 6px 18px rgba(11, 61, 145, 0.1);
            transform: translateY(-2px);
        }

        /* Nhãn % giảm giá ở góc trên bên trái chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #E65100;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 4px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
        }

        /* Hiệu ứng nhịp nhẹ cho nút hotline nổi */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0.45); }
            50% { box-shadow: 0 0 0 9px rgba(230, 81, 0, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn vuốt được */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ========================================================= -->
    <!-- UX BUILDER HEADER: HÀNG TRÊN (LOGO, TÌM KIẾM, GIỎ HÀNG)   -->
    <!-- KHÔNG CÓ NÚT GỌI NGAY TRÊN HEADER ĐỂ TRÁNH TRÀN VIỀN      -->
    <!-- ========================================================= -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- Hàng 1: Logo nhỏ gọn + Tìm kiếm + Giỏ hàng -->
        <div class="site-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-6">
                <!-- Logo chỉnh nhỏ gọn -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group" title="Vận Tải Đà Nẵng - vantaidanang.com">
                    <img
                        src="https://lh3.googleusercontent.com/d/1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy=w500"
                        alt="Logo Vận Tải Đà Nẵng"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[125px] sm:max-w-[155px] object-contain rounded"
                        onerror="handleDriveImageError(this, '1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy', 'VAN TAI DN')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-[13px] md:text-[14px] font-extrabold text-brand-primary tracking-tight whitespace-nowrap">VẬN TẢI ĐÀ NẴNG</span>
                        <span class="text-[10px] font-medium text-slate-500 whitespace-nowrap">vantaidanang.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm gọn đẹp -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-2">
                    <div class="relative flex items-center w-full">
                        <input
                            type="text"
                            id="searchInput"
                            placeholder="Tìm dịch vụ xe tải, chuyển trọ, bảng giá..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-[12px] md:text-[13px] bg-slate-100 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-primary transition"
                        >
                        <button
                            type="submit"
                            aria-label="Tìm kiếm"
                            class="absolute right-0 top-0 h-9 md:h-10 w-9 md:w-10 flex items-center justify-center rounded-r-full bg-brand-primary text-white hover:bg-brand-dark transition"
                        >
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Giỏ hàng chuẩn Flatsome -->
                <button
                    type="button"
                    id="openCartBtn"
                    class="flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-brand-primary/25 bg-brand-light/60 hover:bg-brand-primary hover:text-white text-brand-primary transition shrink-0"
                    aria-label="Xem giỏ hàng"
                >
                    <span class="hidden md:inline text-[12px] font-bold uppercase whitespace-nowrap">Giỏ hàng</span>
                    <span class="relative inline-flex items-center">
                        <i class="fa-solid fa-bag-shopping text-sm md:text-base"></i>
                        <span id="cartCountBadge" class="ml-1 inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold rounded-full bg-brand-accent text-white">0</span>
                    </span>
                </button>
            </div>
        </div>

        <!-- Hàng 2: Thanh Danh Mục (Tối ưu 1 hàng trên máy tính & gọn có dropdown trên điện thoại) -->
        <nav class="bg-brand-primary text-white w-full border-t border-white/10">
            <div class="site-container">
                <!-- DANH MỤC TRÊN MÁY TÍNH: Viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng -->
                <ul class="hidden lg:flex items-center justify-center gap-1 xl:gap-3 h-10 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide">
                    <li>
                        <a href="#trang-chu" class="inline-flex items-center px-3 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Trang chủ</a>
                    </li>

                    <!-- Dropdown Dịch vụ -->
                    <li class="desktop-nav-item">
                        <button type="button" class="desktop-dropdown-trigger inline-flex items-center gap-1.5 px-3 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>Dịch vụ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </button>
                        <ul class="desktop-dropdown absolute left-0 top-full w-72 bg-white text-slate-700 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#dich-vu" onclick="filterByCategory('xe-tai')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Thuê xe tải chở đồ</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-tron-goi')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển trọ trọn gói (A-Z)</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-sinh-vien')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-nha')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển nhà / Căn hộ chung cư</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-van-phong')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Chuyển văn phòng nhỏ</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('boc-xep')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                        </ul>
                    </li>

                    <!-- Dropdown Bảng giá -->
                    <li class="desktop-nav-item">
                        <button type="button" class="desktop-dropdown-trigger inline-flex items-center gap-1.5 px-3 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>Bảng giá</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </button>
                        <ul class="desktop-dropdown absolute left-0 top-full w-80 bg-white text-slate-700 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</a></li>
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Bảng giá gói chuyển trọ trọn gói</a></li>
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary transition">Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)</a></li>
                        </ul>
                    </li>

                    <li>
                        <a href="#quy-trinh" class="inline-flex items-center px-3 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Quy trình</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="inline-flex items-center px-3 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Tin tức</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="inline-flex items-center px-3 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Liên hệ</a>
                    </li>
                </ul>

                <!-- DANH MỤC TRÊN ĐIỆN THOẠI & TABLET: Thanh gọn đẹp + Nút Dropdown xổ xuống -->
                <div class="lg:hidden flex items-center justify-between h-10">
                    <button
                        type="button"
                        id="mobileMenuToggle"
                        class="inline-flex items-center gap-2 text-[12px] font-bold uppercase tracking-wide py-1.5 px-2.5 rounded bg-white/15 hover:bg-white/25 transition"
                        aria-expanded="false"
                        aria-controls="mobileDropdownPanel"
                    >
                        <i class="fa-solid fa-bars text-xs"></i>
                        <span>Danh mục</span>
                        <i id="mobileMenuChevron" class="fa-solid fa-chevron-down text-[10px] transition-transform duration-200"></i>
                    </button>

                    <!-- Lối tắt nhanh 1 dòng gọn gàng trên mobile -->
                    <div class="flex items-center gap-3 text-[11px] font-semibold uppercase overflow-x-auto no-scrollbar pl-2">
                        <a href="#dich-vu" class="whitespace-nowrap hover:text-amber-300">Dịch vụ</a>
                        <a href="#bang-gia" class="whitespace-nowrap hover:text-amber-300">Bảng giá</a>
                        <a href="#quy-trinh" class="whitespace-nowrap hover:text-amber-300">Quy trình</a>
                        <a href="#lien-he" class="whitespace-nowrap hover:text-amber-300">Liên hệ</a>
                    </div>
                </div>
            </div>

            <!-- Menu Dropdown Chi Tiết Trên Điện Thoại -->
            <div id="mobileDropdownPanel" class="hidden lg:hidden bg-white text-slate-800 border-t border-slate-200 shadow-lg w-full">
                <ul class="divide-y divide-slate-100 text-[13px] font-medium">
                    <li>
                        <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold text-brand-primary hover:bg-slate-50">TRANG CHỦ</a>
                    </li>
                    <!-- Mobile Dropdown Dịch vụ -->
                    <li>
                        <div class="flex items-center justify-between px-4 py-2.5 hover:bg-slate-50">
                            <a href="#dich-vu" onclick="closeMobileMenu()" class="font-semibold text-slate-800 flex-1">DỊCH VỤ</a>
                            <button type="button" onclick="toggleMobileSubmenu('mob-sub-dichvu', 'mob-ico-dichvu')" class="p-1.5 px-2.5 rounded bg-slate-100 text-brand-primary" aria-label="Mở danh mục con dịch vụ">
                                <i id="mob-ico-dichvu" class="fa-solid fa-chevron-down text-[11px] transition-transform duration-200"></i>
                            </button>
                        </div>
                        <ul id="mob-sub-dichvu" class="hidden bg-slate-50 border-t border-slate-100 divide-y divide-slate-100 text-[12.5px]">
                            <li><a href="#dich-vu" onclick="filterByCategory('xe-tai'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Thuê xe tải chở đồ</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-tron-goi'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Chuyển trọ trọn gói (A-Z)</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-sinh-vien'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-nha'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Chuyển nhà / Căn hộ chung cư</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-van-phong'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Chuyển văn phòng nhỏ</a></li>
                            <li><a href="#dich-vu" onclick="filterByCategory('boc-xep'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                        </ul>
                    </li>
                    <!-- Mobile Dropdown Bảng giá -->
                    <li>
                        <div class="flex items-center justify-between px-4 py-2.5 hover:bg-slate-50">
                            <a href="#bang-gia" onclick="closeMobileMenu()" class="font-semibold text-slate-800 flex-1">BẢNG GIÁ</a>
                            <button type="button" onclick="toggleMobileSubmenu('mob-sub-banggia', 'mob-ico-banggia')" class="p-1.5 px-2.5 rounded bg-slate-100 text-brand-primary" aria-label="Mở danh mục con bảng giá">
                                <i id="mob-ico-banggia" class="fa-solid fa-chevron-down text-[11px] transition-transform duration-200"></i>
                            </button>
                        </div>
                        <ul id="mob-sub-banggia" class="hidden bg-slate-50 border-t border-slate-100 divide-y divide-slate-100 text-[12.5px]">
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</a></li>
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Bảng giá gói chuyển trọ trọn gói</a></li>
                            <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi'); closeMobileMenu();" class="block pl-7 pr-4 py-2 text-slate-600 hover:text-brand-primary">• Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)</a></li>
                        </ul>
                    </li>
                    <li>
                        <a href="#quy-trinh" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold text-slate-800 hover:bg-slate-50">QUY TRÌNH (Các bước đặt xe &amp; vận chuyển)</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold text-slate-800 hover:bg-slate-50">TIN TỨC</a>
                    </li>
                    <li>
                        <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold text-slate-800 hover:bg-slate-50">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- ========================================================= -->
    <!-- UX BUILDER SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY            -->
    <!-- MÁY TÍNH: 1920x1000 px | ĐIỆN THOẠI: 300x250 px           -->
    <!-- NỀN ĐẬM, CHỮ NỔI BẬT, CÁCH XA VIỀN, KHÔNG THIẾU CHỮ       -->
    <!-- ========================================================= -->
    <section id="trang-chu" class="w-full bg-slate-100 pt-2 md:pt-3 pb-4">
        <div class="site-container">
            <div class="banner-viewport rounded-lg shadow-md select-none" id="heroBannerSlider">
                <div class="banner-track" id="bannerTrack">

                    <!-- BANNER 1 -->
                    <div class="banner-slide">
                        <!-- Ảnh nền đậm màu để chữ nổi bật rõ ràng -->
                        <img
                            src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1600"
                            alt="Thuê xe tải chở đồ Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center opacity-30"
                            onerror="handleDriveImageError(this, '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I', 'XE TAI DA NANG')"
                        >
                        <!-- Lớp phủ màu đậm tạo tương phản mạnh -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#061A3E]/95 via-[#09275C]/90 to-[#0B3D91]/75"></div>

                        <!-- Nội dung nằm trọn trong khung an toàn, cách xa viền ảnh -->
                        <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-10 md:px-16 lg:px-24">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                                <!-- Cột chữ nổi bật -->
                                <div class="md:col-span-7 text-left space-y-2 md:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400">
                                        VẬN TẢI ĐÀ NẴNG • VANTAIDANANG.COM
                                    </p>
                                    <h1 class="text-[17px] sm:text-[22px] md:text-[32px] lg:text-[42px] font-extrabold text-white leading-tight drop-shadow">
                                        THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN NHÀ GIÁ RẺ ĐÀ NẴNG
                                    </h1>
                                    <p class="text-[11px] sm:text-[13px] md:text-[16px] lg:text-[18px] text-slate-100 leading-relaxed max-w-2xl">
                                        Đầy đủ xe 500kg – 1 tấn – 1.5 tấn – 2 tấn. Có mặt sau 15 phút, báo giá minh bạch, không phát sinh chi phí.
                                    </p>
                                    <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2.5">
                                        <a href="#bao-gia-nhanh" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-xs md:text-sm shadow transition">
                                            <span>Nhận báo giá ngay</span>
                                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                        </a>
                                        <a href="tel:0974777076" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/40 text-white font-bold text-[11px] sm:text-xs md:text-sm transition">
                                            <i class="fa-solid fa-phone text-[10px]"></i>
                                            <span>0974.777.076</span>
                                        </a>
                                    </div>
                                </div>

                                <!-- Hình ảnh thực tế nằm gọn bên trong banner trên máy tính -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-md aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-brand-dark">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1000"
                                            alt="Xe tải chở hàng tại Đà Nẵng"
                                            class="w-full h-full object-cover"
                                            onerror="handleDriveImageError(this, '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I', 'THUE XE TAI')"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="banner-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1600"
                            alt="Chuyển trọ trọn gói A-Z Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center opacity-30"
                            onerror="handleDriveImageError(this, '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0', 'CHUYEN TRO TRON GOI')"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#0A1E40]/95 via-[#102E63]/90 to-[#8F3200]/80"></div>

                        <!-- Nội dung nằm trọn trong khung an toàn, cách xa viền ảnh -->
                        <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-10 md:px-16 lg:px-24">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                                <!-- Cột chữ nổi bật -->
                                <div class="md:col-span-7 text-left space-y-2 md:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                                        ƯU ĐÃI SINH VIÊN &amp; GIA ĐÌNH TẠI ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-[17px] sm:text-[22px] md:text-[32px] lg:text-[42px] font-extrabold text-white leading-tight drop-shadow">
                                        CHUYỂN TRỌ TRỌN GÓI (A-Z) &amp; BỐC XẾP CHUYÊN NGHIỆP
                                    </h2>
                                    <p class="text-[11px] sm:text-[13px] md:text-[16px] lg:text-[18px] text-slate-100 leading-relaxed max-w-2xl">
                                        Hỗ trợ đóng gói, tháo lắp giường tủ, bưng bê tận phòng. Cam kết bảo vệ đồ đạc an toàn 100%, tiết kiệm chi phí tối đa.
                                    </p>
                                    <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2.5">
                                        <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-xs md:text-sm shadow transition">
                                            <span>Xem bảng giá ưu đãi</span>
                                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                        </a>
                                        <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/40 text-white font-bold text-[11px] sm:text-xs md:text-sm transition">
                                            <span>Xem dịch vụ</span>
                                        </a>
                                    </div>
                                </div>

                                <!-- Hình ảnh thực tế nằm gọn bên trong banner trên máy tính -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-md aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-brand-dark">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1000"
                                            alt="Dịch vụ chuyển phòng trọ trọn gói Đà Nẵng"
                                            class="w-full h-full object-cover"
                                            onerror="handleDriveImageError(this, '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0', 'CHUYEN TRO A-Z')"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng trái / phải nhỏ gọn -->
                <button type="button" id="bannerPrev" aria-label="Banner trước" class="absolute left-2 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-9 md:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs"></i>
                </button>
                <button type="button" id="bannerNext" aria-label="Banner tiếp theo" class="absolute right-2 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-9 md:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs"></i>
                </button>

                <!-- Dấu chấm chỉ báo trang banner -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="banner-dot w-6 h-1.5 rounded-full bg-white transition-all" data-slide="0" aria-label="Chuyển đến banner 1"></button>
                    <button type="button" class="banner-dot w-2.5 h-1.5 rounded-full bg-white/45 transition-all" data-slide="1" aria-label="Chuyển đến banner 2"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- UX BUILDER SECTION 2: DANH MỤC DỊCH VỤ CHÍNH (FLATSOME)   -->
    <!-- 2 CỘT TRÊN ĐIỆN THOẠI | 3-6 CỘT TRÊN MÁY TÍNH             -->
    <!-- TÊN SẢN PHẨM CHỮ NHỎ CHUẨN FLATSOME, % GIẢM GIÁ GÓC TRÁI  -->
    <!-- ========================================================= -->
    <section id="dich-vu" class="py-6 md:py-9 bg-white">
        <div class="site-container">
            <div class="flatsome-section-title">
                <span>Dịch Vụ Vận Tải Đà Nẵng</span>
            </div>

            <!-- Thanh lọc danh mục nhỏ gọn, 1 hàng mượt mà -->
            <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-5">
                <button type="button" onclick="filterByCategory('all')" data-cat="all" class="cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-brand-primary text-white transition whitespace-nowrap">Tất cả dịch vụ</button>
                <button type="button" onclick="filterByCategory('xe-tai')" data-cat="xe-tai" class="cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary transition whitespace-nowrap">Thuê xe tải chở đồ</button>
                <button type="button" onclick="filterByCategory('chuyen-tro-tron-goi')" data-cat="chuyen-tro-tron-goi" class="cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary transition whitespace-nowrap">Chuyển trọ trọn gói (A-Z)</button>
                <button type="button" onclick="filterByCategory('chuyen-tro-sinh-vien')" data-cat="chuyen-tro-sinh-vien" class="cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary transition whitespace-nowrap">Chuyển trọ sinh viên</button>
                <button type="button" onclick="filterByCategory('chuyen-nha')" data-cat="chuyen-nha" class="cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary transition whitespace-nowrap">Chuyển nhà / Chung cư</button>
                <button type="button" onclick="filterByCategory('chuyen-van-phong')" data-cat="chuyen-van-phong" class="cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary transition whitespace-nowrap">Văn phòng nhỏ</button>
                <button type="button" onclick="filterByCategory('boc-xep')" data-cat="boc-xep" class="cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary transition whitespace-nowrap">Bốc xếp / Tháo lắp</button>
            </div>

            <!-- Lưới sản phẩm / dịch vụ chuẩn Flatsome: 2 cột trên mobile, 3 cột tablet, 4 cột desktop -->
            <div id="serviceProductGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                <!-- Nội dung được render tự động bằng JavaScript bên dưới để hỗ trợ tìm kiếm, lọc và giỏ hàng -->
            </div>

            <!-- Trạng thái không tìm thấy kết quả -->
            <div id="noSearchResult" class="hidden text-center py-8 bg-slate-50 rounded-lg border border-slate-200 mt-4">
                <p class="text-sm text-slate-600 mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa bạn nhập.</p>
                <button type="button" onclick="resetFilters()" class="px-4 py-2 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark transition">Xem tất cả dịch vụ</button>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- UX BUILDER SECTION 3: BẢNG GIÁ CÔNG KHAI                  -->
    <!-- 1. THEO TẢI TRỌNG | 2. GÓI CHUYỂN TRỌ | 3. PHỤ PHÍ        -->
    <!-- ========================================================= -->
    <section id="bang-gia" class="py-7 md:py-10 bg-slate-50 border-y border-slate-200/80">
        <div class="site-container">
            <div class="flatsome-section-title">
                <span>Bảng Giá Dịch Vụ Đà Nẵng</span>
            </div>

            <!-- Tab chọn bảng giá gọn gàng -->
            <div class="flex flex-wrap items-center justify-center gap-2 mb-5">
                <button type="button" onclick="switchPriceTab('tab-tai-trong')" data-price-tab="tab-tai-trong" class="price-tab-btn px-3.5 py-2 rounded-md text-[12px] md:text-[13px] font-bold bg-brand-primary text-white shadow-sm transition">
                    Thuê xe theo tải trọng
                </button>
                <button type="button" onclick="switchPriceTab('tab-chuyen-tro')" data-price-tab="tab-chuyen-tro" class="price-tab-btn px-3.5 py-2 rounded-md text-[12px] md:text-[13px] font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Gói chuyển trọ trọn gói
                </button>
                <button type="button" onclick="switchPriceTab('tab-phu-phi')" data-price-tab="tab-phu-phi" class="price-tab-btn px-3.5 py-2 rounded-md text-[12px] md:text-[13px] font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">
                    Bảng phụ phí
                </button>
            </div>

            <!-- TAB 1: Bảng giá thuê xe theo tải trọng -->
            <div id="tab-tai-trong" class="price-tab-content bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden">
                <div class="px-4 py-3 bg-brand-light/70 border-b border-slate-200">
                    <h3 class="text-[13.5px] md:text-[15px] font-bold text-brand-primary">Bảng giá thuê xe tải chở đồ theo tải trọng (Nội thành Đà Nẵng)</h3>
                </div>
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-[12px] md:text-[13.5px]">
                        <thead>
                            <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                                <th class="py-2.5 px-3 md:px-4 font-bold">Loại xe tải</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Kích thước thùng (D×R×C)</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Giá mở cửa (4km đầu)</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Cước km tiếp theo</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Phù hợp</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Xe tải 500kg</td>
                                <td class="py-2.5 px-3 md:px-4">2.0m × 1.4m × 1.4m</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">200.000đ</td>
                                <td class="py-2.5 px-3 md:px-4">12.000đ / km</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Chuyển trọ sinh viên, chở hàng gọn nhẹ</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Xe tải 1 tấn</td>
                                <td class="py-2.5 px-3 md:px-4">3.0m × 1.6m × 1.6m</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">280.000đ</td>
                                <td class="py-2.5 px-3 md:px-4">14.000đ / km</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Chuyển phòng trọ đủ đồ, tủ lạnh, máy giặt</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Xe tải 1.5 tấn</td>
                                <td class="py-2.5 px-3 md:px-4">3.4m × 1.7m × 1.7m</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">350.000đ</td>
                                <td class="py-2.5 px-3 md:px-4">16.000đ / km</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Chuyển căn hộ 1-2 phòng ngủ, hàng kinh doanh</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Xe tải 2 tấn</td>
                                <td class="py-2.5 px-3 md:px-4">4.2m × 1.8m × 1.8m</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">450.000đ</td>
                                <td class="py-2.5 px-3 md:px-4">18.000đ / km</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Chuyển nhà nguyên căn, văn phòng, đi tỉnh</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
            <div id="tab-chuyen-tro" class="price-tab-content hidden bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden">
                <div class="px-4 py-3 bg-brand-light/70 border-b border-slate-200">
                    <h3 class="text-[13.5px] md:text-[15px] font-bold text-brand-primary">Bảng giá gói chuyển trọ trọn gói (A-Z) tại Đà Nẵng</h3>
                </div>
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-[12px] md:text-[13.5px]">
                        <thead>
                            <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                                <th class="py-2.5 px-3 md:px-4 font-bold">Tên gói dịch vụ</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Bao gồm nhân công &amp; xe</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Giá niêm yết</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Giá ưu đãi</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Gói Sinh Viên Tiết Kiệm</td>
                                <td class="py-2.5 px-3 md:px-4">Xe 500kg + Tài xế phụ xếp đồ lên xuống xe (nội thành &lt; 8km)</td>
                                <td class="py-2.5 px-3 md:px-4 line-through text-slate-400">350.000đ</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">280.000đ</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Gói Chuyển Trọ Trọn Gói A-Z (Ít đồ)</td>
                                <td class="py-2.5 px-3 md:px-4">Xe 1 tấn + 2 nhân viên bốc xếp, đóng gói thùng carton, bọc màng PE</td>
                                <td class="py-2.5 px-3 md:px-4 line-through text-slate-400">650.000đ</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">550.000đ</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Gói Chuyển Trọ Gia Đình / Căn Hộ 1PN</td>
                                <td class="py-2.5 px-3 md:px-4">Xe 1.5 tấn + 3 nhân viên bốc xếp, tháo lắp giường tủ, máy giặt</td>
                                <td class="py-2.5 px-3 md:px-4 line-through text-slate-400">1.250.000đ</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">990.000đ</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Gói Chuyển Nhà Nguyên Căn / Văn Phòng</td>
                                <td class="py-2.5 px-3 md:px-4">Xe 2 tấn + 4 nhân viên trọn gói đóng gói, tháo lắp, sắp xếp hoàn thiện</td>
                                <td class="py-2.5 px-3 md:px-4 line-through text-slate-400">2.200.000đ</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">1.850.000đ</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- TAB 3: Phụ phí -->
            <div id="tab-phu-phi" class="price-tab-content hidden bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden">
                <div class="px-4 py-3 bg-brand-light/70 border-b border-slate-200">
                    <h3 class="text-[13.5px] md:text-[15px] font-bold text-brand-primary">Bảng phụ phí minh bạch (Nếu có phát sinh thực tế)</h3>
                </div>
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-[12px] md:text-[13.5px]">
                        <thead>
                            <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                                <th class="py-2.5 px-3 md:px-4 font-bold">Hạng mục phụ phí</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Đơn giá tham khảo</th>
                                <th class="py-2.5 px-3 md:px-4 font-bold">Ghi chú áp dụng</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Phí chờ xe</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">60.000đ – 80.000đ / giờ</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Miễn phí 45 phút đầu bốc xếp, chỉ tính khi chờ quá giờ quy định</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Phí vận chuyển đi tỉnh</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">11.000đ – 15.000đ / km</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Đi Hội An, Tam Kỳ, Huế, Quảng Ngãi... Giảm 50% chiều về trong ngày</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Phí bưng bê lên lầu (thang bộ)</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">50.000đ – 100.000đ / lầu</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Áp dụng cho phòng trọ/chung cư không có thang máy hoặc hẻm sâu xe đẩy</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-2.5 px-3 md:px-4 font-semibold text-brand-primary">Tháo lắp tủ gỗ, giường, điều hòa</td>
                                <td class="py-2.5 px-3 md:px-4 font-bold text-brand-accent">100.000đ – 350.000đ / món</td>
                                <td class="py-2.5 px-3 md:px-4 text-slate-600">Báo giá cố định trước khi làm, không tự ý thu thêm</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- UX BUILDER SECTION 4: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN       -->
    <!-- ========================================================= -->
    <section id="quy-trinh" class="py-7 md:py-10 bg-white">
        <div class="site-container">
            <div class="flatsome-section-title">
                <span>Quy Trình Đặt Xe &amp; Vận Chuyển</span>
            </div>

            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
                <div class="p-4 rounded-lg border border-slate-200 bg-slate-50/70 text-center">
                    <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-brand-primary text-white flex items-center justify-center font-bold text-base">1</div>
                    <h3 class="text-[13px] md:text-[14px] font-bold text-slate-800 mb-1.5">Tiếp nhận yêu cầu</h3>
                    <p class="text-[11.5px] md:text-[12.5px] text-slate-600 leading-relaxed">Khách hàng gọi 0974.777.076, nhắn Zalo hoặc điền form địa chỉ đi – đến và lượng đồ đạc.</p>
                </div>

                <div class="p-4 rounded-lg border border-slate-200 bg-slate-50/70 text-center">
                    <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-brand-primary text-white flex items-center justify-center font-bold text-base">2</div>
                    <h3 class="text-[13px] md:text-[14px] font-bold text-slate-800 mb-1.5">Tư vấn &amp; Báo giá</h3>
                    <p class="text-[11.5px] md:text-[12.5px] text-slate-600 leading-relaxed">Tư vấn loại xe tải phù hợp nhất (500kg – 2 tấn) và chốt giá trọn gói minh bạch trước khi đi.</p>
                </div>

                <div class="p-4 rounded-lg border border-slate-200 bg-slate-50/70 text-center">
                    <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-brand-primary text-white flex items-center justify-center font-bold text-base">3</div>
                    <h3 class="text-[13px] md:text-[14px] font-bold text-slate-800 mb-1.5">Đóng gói &amp; Vận chuyển</h3>
                    <p class="text-[11.5px] md:text-[12.5px] text-slate-600 leading-relaxed">Xe đến đúng giờ, hỗ trợ tháo lắp, bao bọc chống trầy xước và vận chuyển an toàn đến nơi mới.</p>
                </div>

                <div class="p-4 rounded-lg border border-slate-200 bg-slate-50/70 text-center">
                    <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-brand-accent text-white flex items-center justify-center font-bold text-base">4</div>
                    <h3 class="text-[13px] md:text-[14px] font-bold text-slate-800 mb-1.5">Nghiệm thu &amp; Thanh toán</h3>
                    <p class="text-[11.5px] md:text-[12.5px] text-slate-600 leading-relaxed">Sắp xếp đồ gọn gàng, khách kiểm tra đầy đủ tài sản rồi mới tiến hành thanh toán.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- UX BUILDER SECTION 5: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ    -->
    <!-- ========================================================= -->
    <section id="bao-gia-nhanh" class="py-7 md:py-10 bg-brand-light/60 border-y border-slate-200">
        <div class="site-container">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white p-4 sm:p-6 md:p-8 rounded-xl border border-slate-200 shadow-sm">
                <!-- Cột thông tin cam kết -->
                <div class="lg:col-span-5 space-y-3">
                    <h2 class="text-[18px] md:text-[22px] font-extrabold text-brand-primary uppercase">Yêu Cầu Báo Giá Nhanh</h2>
                    <p class="text-[13px] md:text-[14px] text-slate-600 leading-relaxed">
                        Để lại thông tin chuyến hàng hoặc nhu cầu chuyển trọ, chuyển nhà tại Đà Nẵng. Nhân viên điều phối của <strong>vantaidanang.com</strong> sẽ gọi lại báo giá ưu đãi trong vòng 5 phút.
                    </p>
                    <ul class="space-y-2 text-[12.5px] md:text-[13.5px] text-slate-700 pt-1">
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-primary"></i><span>Phục vụ 24/7 tất cả các quận tại Đà Nẵng</span></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-primary"></i><span>Xe tải thùng kín sạch sẽ, chạy an toàn mưa nắng</span></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-brand-primary"></i><span>Cam kết đúng giá báo, đền bù 100% nếu hư hại</span></li>
                    </ul>
                    <div class="pt-2">
                        <p class="text-xs text-slate-500">Hoặc gọi trực tiếp tổng đài điều xe:</p>
                        <a href="tel:0974777076" class="inline-flex items-center gap-2 text-lg md:text-xl font-extrabold text-brand-accent hover:underline mt-0.5">
                            <i class="fa-solid fa-phone-volume"></i>
                            <span>0974.777.076</span>
                        </a>
                    </div>
                </div>

                <!-- Cột Form nhập liệu -->
                <div class="lg:col-span-7">
                    <form id="quoteRequestForm" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label for="qName" class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                            <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-[13px] border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary">
                        </div>
                        <div>
                            <label for="qPhone" class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                            <input type="tel" id="qPhone" required placeholder="Ví dụ: 0974.777.076" class="w-full px-3 py-2 text-[13px] border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary">
                        </div>
                        <div>
                            <label for="qService" class="block text-[12px] font-semibold text-slate-700 mb-1">Dịch vụ cần thuê *</label>
                            <select id="qService" class="w-full px-3 py-2 text-[13px] border border-slate-300 rounded-md bg-white focus:outline-none focus:border-brand-primary">
                                <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ (500kg - 2 tấn)</option>
                                <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                                <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                                <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                                <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                                <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                            </select>
                        </div>
                        <div>
                            <label for="qTruck" class="block text-[12px] font-semibold text-slate-700 mb-1">Loại xe dự kiến</label>
                            <select id="qTruck" class="w-full px-3 py-2 text-[13px] border border-slate-300 rounded-md bg-white focus:outline-none focus:border-brand-primary">
                                <option value="Cần tư vấn chọn xe">Cần tư vấn chọn xe phù hợp</option>
                                <option value="Xe tải 500kg">Xe tải 500kg</option>
                                <option value="Xe tải 1 tấn">Xe tải 1 tấn</option>
                                <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn</option>
                                <option value="Xe tải 2 tấn">Xe tải 2 tấn</option>
                            </select>
                        </div>
                        <div>
                            <label for="qFrom" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đi (Đà Nẵng)</label>
                            <input type="text" id="qFrom" placeholder="VD: Quận Hải Châu / Liên Chiểu..." class="w-full px-3 py-2 text-[13px] border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary">
                        </div>
                        <div>
                            <label for="qTo" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đến</label>
                            <input type="text" id="qTo" placeholder="VD: Quận Sơn Trà / Cẩm Lệ..." class="w-full px-3 py-2 text-[13px] border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary">
                        </div>
                        <div class="sm:col-span-2">
                            <label for="qNote" class="block text-[12px] font-semibold text-slate-700 mb-1">Mô tả ngắn đồ đạc &amp; thời gian chuyển</label>
                            <textarea id="qNote" rows="2" placeholder="VD: 1 tủ lạnh, 1 máy giặt, giường gỗ cần tháo lắp, chuyển sáng mai..." class="w-full px-3 py-2 text-[13px] border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary"></textarea>
                        </div>
                        <div class="sm:col-span-2 pt-1">
                            <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-md bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[13px] uppercase tracking-wide shadow transition">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- UX BUILDER SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC     -->
    <!-- SỬ DỤNG 3 ẢNH DRIVE NGƯỜI DÙNG CUNG CẤP                   -->
    <!-- ========================================================= -->
    <section id="tin-tuc" class="py-7 md:py-10 bg-white">
        <div class="site-container">
            <div class="flatsome-section-title">
                <span>Tin Tức &amp; Kinh Nghiệm Vận Chuyển</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 md:gap-5">
                <!-- Bài viết 1 -->
                <article class="bg-white border border-slate-200 rounded-lg overflow-hidden hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img
                            src="https://lh3.googleusercontent.com/d/1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76=w900"
                            alt="Kinh nghiệm thuê xe tải chuyển trọ sinh viên Đà Nẵng tiết kiệm"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleDriveImageError(this, '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76', 'TIN TUC 1')"
                        >
                    </div>
                    <div class="p-4 flex flex-col flex-1">
                        <span class="text-[11px] font-medium text-slate-400 mb-1">Kinh nghiệm chuyển trọ • Đà Nẵng</span>
                        <h3 class="text-[14px] md:text-[15px] font-bold text-slate-800 leading-snug mb-2">
                            Kinh nghiệm thuê xe tải chuyển phòng trọ sinh viên Đà Nẵng siêu tiết kiệm
                        </h3>
                        <p class="text-[12.5px] text-slate-600 leading-relaxed mb-3 flex-1">
                            Hướng dẫn cách phân loại đồ đạc, chọn tải trọng xe 500kg hay 1 tấn và đặt lịch chuyển trọ giúp sinh viên giảm đến 30% chi phí.
                        </p>
                        <button type="button" onclick="openArticleModal(0)" class="self-start text-[12px] font-bold text-brand-primary hover:text-brand-accent transition">
                            Đọc chi tiết <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </button>
                    </div>
                </article>

                <!-- Bài viết 2 -->
                <article class="bg-white border border-slate-200 rounded-lg overflow-hidden hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img
                            src="https://lh3.googleusercontent.com/d/1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0=w900"
                            alt="Cách đóng gói đồ điện tử và nội thất khi chuyển chung cư"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleDriveImageError(this, '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0', 'TIN TUC 2')"
                        >
                    </div>
                    <div class="p-4 flex flex-col flex-1">
                        <span class="text-[11px] font-medium text-slate-400 mb-1">Mẹo chuyển nhà • Chung cư</span>
                        <h3 class="text-[14px] md:text-[15px] font-bold text-slate-800 leading-snug mb-2">
                            Hướng dẫn bọc lót tủ lạnh, máy giặt và đồ dễ vỡ an toàn khi chuyển nhà
                        </h3>
                        <p class="text-[12.5px] text-slate-600 leading-relaxed mb-3 flex-1">
                            Những lưu ý quan trọng trước khi rút điện tủ lạnh, tháo ống xả máy giặt và sử dụng màng PE chống trầy xước nội thất gỗ.
                        </p>
                        <button type="button" onclick="openArticleModal(1)" class="self-start text-[12px] font-bold text-brand-primary hover:text-brand-accent transition">
                            Đọc chi tiết <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </button>
                    </div>
                </article>

                <!-- Bài viết 3 -->
                <article class="bg-white border border-slate-200 rounded-lg overflow-hidden hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img
                            src="https://lh3.googleusercontent.com/d/1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt=w900"
                            alt="Lưu ý giờ cấm xe tải các tuyến đường trung tâm Đà Nẵng"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleDriveImageError(this, '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt', 'TIN TUC 3')"
                        >
                    </div>
                    <div class="p-4 flex flex-col flex-1">
                        <span class="text-[11px] font-medium text-slate-400 mb-1">Cẩm nang vận tải • Giao thông</span>
                        <h3 class="text-[14px] md:text-[15px] font-bold text-slate-800 leading-snug mb-2">
                            Cập nhật khung giờ lưu thông xe tải và quy định chuyển đồ chung cư Đà Nẵng
                        </h3>
                        <p class="text-[12.5px] text-slate-600 leading-relaxed mb-3 flex-1">
                            Nắm rõ khung giờ xe tải nhỏ 500kg – 1.5 tấn vào phố và thủ tục đăng ký thang máy hàng giúp việc chuyển nhà diễn ra suôn sẻ.
                        </p>
                        <button type="button" onclick="openArticleModal(2)" class="self-start text-[12px] font-bold text-brand-primary hover:text-brand-accent transition">
                            Đọc chi tiết <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </button>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- UX BUILDER SECTION 7: GOOGLE MAP & FANPAGE TRANG CHỦ      -->
    <!-- ========================================================= -->
    <section id="lien-he" class="py-7 md:py-10 bg-slate-50 border-t border-slate-200">
        <div class="site-container">
            <div class="flatsome-section-title">
                <span>Bản Đồ &amp; Kết Nối Fanpage</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                <!-- Cột Google Maps Đà Nẵng -->
                <div class="lg:col-span-7 bg-white rounded-lg border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <i class="fa-solid fa-location-dot text-brand-accent"></i>
                            <h3 class="text-[13.5px] md:text-[14.5px] font-bold text-slate-800">Bản đồ hoạt động – Vận Tải Đà Nẵng</h3>
                        </div>
                        <a href="https://maps.google.com/?q=Da+Nang,+Vietnam" target="_blank" rel="noopener noreferrer" class="text-[11.5px] font-semibold text-brand-primary hover:underline whitespace-nowrap">
                            Mở Google Maps <i class="fa-solid fa-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>
                    <div class="w-full h-[290px] sm:h-[340px] flex-1 bg-slate-100">
                        <iframe
                            title="Bản đồ Vận Tải Đà Nẵng"
                            src="https://www.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                        ></iframe>
                    </div>
                </div>

                <!-- Cột Fanpage Facebook đưa ra ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-lg border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                            <h3 class="text-[13.5px] md:text-[14.5px] font-bold text-slate-800">Fanpage Facebook Chính Thức</h3>
                        </div>
                        <span class="text-[11px] font-semibold text-slate-500">vantaidanang.com</span>
                    </div>

                    <!-- Card Fanpage trực quan (Dễ thay thế bằng Facebook Page Plugin trên UX Builder) -->
                    <div class="p-4 flex-1 flex flex-col justify-between bg-slate-50/40">
                        <!-- Header Fanpage -->
                        <div class="rounded-lg overflow-hidden border border-slate-200 bg-white">
                            <div class="relative h-28 bg-brand-dark overflow-hidden">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n=w800"
                                    alt="Ảnh bìa Fanpage Vận Tải Đà Nẵng"
                                    class="w-full h-full object-cover opacity-55"
                                    onerror="handleDriveImageError(this, '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n', 'FANPAGE')"
                                >
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
                                <div class="absolute bottom-2.5 left-3 right-3 flex items-end gap-2.5">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy=w300"
                                        alt="Avatar Fanpage"
                                        class="w-12 h-12 rounded-md border-2 border-white bg-white object-contain p-0.5 shrink-0"
                                        onerror="handleDriveImageError(this, '1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy', 'LOGO')"
                                    >
                                    <div class="min-w-0 text-white">
                                        <p class="text-[14px] font-bold leading-tight truncate">Vận Tải Đà Nẵng - Chuyển Nhà Trọn Gói</p>
                                        <p class="text-[11px] text-slate-200">5.820 lượt thích • Phản hồi trong vài phút</p>
                                    </div>
                                </div>
                            </div>

                            <!-- Bài đăng ghim trên Fanpage -->
                            <div class="p-3.5 space-y-2.5">
                                <p class="text-[12.5px] text-slate-700 leading-relaxed">
                                    Xe tải 500kg – 1 tấn – 1.5 tấn – 2 tấn luôn sẵn sàng phục vụ khắp Đà Nẵng! Nhận chuyển trọ sinh viên giá rẻ, chuyển căn hộ chung cư, văn phòng và bốc xếp trọn gói A-Z. Gọi ngay <strong>0974.777.076</strong> để nhận giá tốt nhất hôm nay.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 pt-1">
                                    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded bg-[#1877F2] hover:bg-[#145dbf] text-white text-[12px] font-bold transition">
                                        <i class="fa-brands fa-facebook-f"></i>
                                        <span>Theo dõi Fanpage</span>
                                    </a>
                                    <a href="https://m.me/" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded bg-slate-100 hover:bg-slate-200 text-slate-800 text-[12px] font-bold border border-slate-200 transition">
                                        <i class="fa-brands fa-facebook-messenger text-[#0084FF]"></i>
                                        <span>Nhắn tin báo giá</span>
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- Thông tin liên hệ nhanh dưới Fanpage -->
                        <div class="mt-3 p-3 rounded-lg bg-brand-light/70 border border-brand-primary/15 text-[12.5px] space-y-1 text-slate-700">
                            <p><strong>Website:</strong> vantaidanang.com</p>
                            <p><strong>Địa chỉ:</strong> Đà Nẵng</p>
                            <p><strong>Hotline / Zalo:</strong> <a href="tel:0974777076" class="font-bold text-brand-accent">0974.777.076</a></p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================================= -->
    <!-- UX BUILDER FOOTER: CHÂN TRANG CHUẨN FLATSOME              -->
    <!-- ========================================================= -->
    <footer class="bg-brand-dark text-slate-200 pt-8 pb-6">
        <div class="site-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-white/15 text-[12.5px]">
                <!-- Cột 1: Giới thiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy=w400"
                            alt="Logo Vận Tải Đà Nẵng"
                            class="h-10 w-auto max-w-[130px] object-contain bg-white rounded p-1"
                            onerror="handleDriveImageError(this, '1cNDJq9fNNGKObpKjI2f8ElUaiVlUVHHy', 'VAN TAI DN')"
                        >
                        <div>
                            <p class="font-extrabold text-white text-sm">VẬN TẢI ĐÀ NẴNG</p>
                            <p class="text-[11px] text-amber-300">vantaidanang.com</p>
                        </div>
                    </div>
                    <p class="text-slate-300 leading-relaxed">
                        Đơn vị chuyên cung cấp dịch vụ cho thuê xe tải chở đồ, chuyển phòng trọ sinh viên, chuyển nhà trọn gói và bốc xếp uy tín hàng đầu tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3">Danh Mục Dịch Vụ</h4>
                    <ul class="space-y-1.5 text-slate-300">
                        <li><a href="#dich-vu" onclick="filterByCategory('xe-tai')" class="hover:text-amber-300 transition">• Thuê xe tải chở đồ</a></li>
                        <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-tron-goi')" class="hover:text-amber-300 transition">• Chuyển trọ trọn gói (A-Z)</a></li>
                        <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-sinh-vien')" class="hover:text-amber-300 transition">• Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                        <li><a href="#dich-vu" onclick="filterByCategory('chuyen-nha')" class="hover:text-amber-300 transition">• Chuyển nhà / Căn hộ chung cư</a></li>
                        <li><a href="#dich-vu" onclick="filterByCategory('chuyen-van-phong')" class="hover:text-amber-300 transition">• Chuyển văn phòng nhỏ</a></li>
                        <li><a href="#dich-vu" onclick="filterByCategory('boc-xep')" class="hover:text-amber-300 transition">• Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3">Thông Tin Hữu Ích</h4>
                    <ul class="space-y-1.5 text-slate-300">
                        <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="hover:text-amber-300 transition">• Bảng giá thuê xe theo tải trọng</a></li>
                        <li><a href="#bang-gia" onclick="switchPriceTab('tab-chuyen-tro')" class="hover:text-amber-300 transition">• Bảng giá gói chuyển trọ trọn gói</a></li>
                        <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="hover:text-amber-300 transition">• Bảng phụ phí vận chuyển</a></li>
                        <li><a href="#quy-trinh" class="hover:text-amber-300 transition">• Quy trình đặt xe &amp; vận chuyển</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">• Tin tức &amp; Kinh nghiệm</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên hệ -->
                <div>
                    <h4 class="text-white font-bold uppercase text-[13px] mb-3">Thông Tin Liên Hệ</h4>
                    <ul class="space-y-2 text-slate-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-amber-400 mt-1"></i>
                            <span>Địa chỉ: Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-amber-400"></i>
                            <a href="tel:0974777076" class="font-bold text-white hover:text-amber-300">0974.777.076</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-amber-400"></i>
                            <span>vantaidanang.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-clock text-amber-400"></i>
                            <span>Hoạt động: 24/7 (Cả Lễ &amp; Chủ Nhật)</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 text-center text-[11.5px] text-slate-400">
                © 2026 <strong>vantaidanang.com</strong> – Dịch Vụ Vận Tải Đà Nẵng. Tất cả quyền được bảo lưu.
            </div>
        </div>
    </footer>

    <!-- ========================================================= -->
    <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE          -->
    <!-- TƯƠNG THÍCH TỐT TRÊN CẢ MÁY TÍNH VÀ ĐIỆN THOẠI            -->
    <!-- ========================================================= -->
    <div class="fixed bottom-4 right-3 sm:bottom-5 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a
            href="https://zalo.me/0974777076"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Chat Zalo 0974.777.076"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0052CC] text-white rounded-full shadow-lg pl-2.5 pr-3 sm:pl-3 sm:pr-4 py-2 transition"
        >
            <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="text-[11.5px] sm:text-[12.5px] font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a
            href="https://www.facebook.com/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Nhắn tin Facebook"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145dbf] text-white rounded-full shadow-lg pl-2.5 pr-3 sm:pl-3 sm:pr-4 py-2 transition"
        >
            <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-xs"></i>
            </span>
            <span class="text-[11.5px] sm:text-[12.5px] font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a
            href="tel:0974777076"
            aria-label="Gọi Hotline 0974.777.076"
            class="pulse-hotline flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-lg pl-2.5 pr-3.5 sm:pl-3 sm:pr-4 py-2 transition"
        >
            <span class="w-7 h-7 rounded-full bg-white text-brand-accent flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-xs"></i>
            </span>
            <span class="text-[11.5px] sm:text-[12.5px] font-extrabold whitespace-nowrap">0974.777.076</span>
        </a>
    </div>

    <!-- ========================================================= -->
    <!-- NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME (OFF-CANVAS CART)        -->
    <!-- ========================================================= -->
    <div id="cartOverlay" class="hidden fixed inset-0 z-50 bg-black/50 transition-opacity"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 z-50 h-full w-full max-w-sm bg-white shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="px-4 py-3.5 border-b border-slate-200 flex items-center justify-between bg-brand-primary text-white">
            <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ Dịch Vụ Dự Kiến</h3>
            <button type="button" id="closeCartBtn" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-base"></i>
            </button>
        </div>

        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách dịch vụ trong giỏ -->
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-700">Tạm tính:</span>
                <span id="cartTotalText" class="font-extrabold text-brand-accent text-base">0đ</span>
            </div>
            <button type="button" onclick="proceedToQuoteFromCart()" class="w-full py-2.5 rounded-md bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs uppercase tracking-wide transition">
                Gửi yêu cầu đặt dịch vụ
            </button>
        </div>
    </aside>

    <!-- ========================================================= -->
    <!-- MODAL XEM CHI TIẾT BÀI VIẾT TIN TỨC                       -->
    <!-- ========================================================= -->
    <div id="articleModal" class="hidden fixed inset-0 z-50 bg-black/60 flex items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-white px-4 py-3 border-b border-slate-200 flex items-center justify-between">
                <h3 id="modalArticleTitle" class="text-sm sm:text-base font-bold text-brand-primary pr-4"></h3>
                <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="p-4 sm:p-5 space-y-3">
                <img id="modalArticleImg" src="" alt="" class="w-full aspect-[16/9] object-cover rounded-lg">
                <div id="modalArticleBody" class="text-[13px] sm:text-[14px] text-slate-700 leading-relaxed space-y-2.5"></div>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- THÔNG BÁO TOAST (THAY THẾ HOÀN TOÀN ALERT)                -->
    <!-- ========================================================= -->
    <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden max-w-[92vw] sm:max-w-md bg-brand-dark text-white px-4 py-2.5 rounded-lg shadow-xl border border-white/15 text-[12.5px] font-medium flex items-center gap-2">
        <i class="fa-solid fa-circle-check text-amber-400"></i>
        <span id="toastMessage"></span>
    </div>

    <!-- ========================================================= -->
    <!-- JAVASCRIPT XỬ LÝ TƯƠNG TÁC WEBSITE                        -->
    <!-- ========================================================= -->
    <script>
        /**
         * Xử lý dự phòng tải ảnh Google Drive nếu 1 endpoint gặp lỗi mạng
         */
        function handleDriveImageError(imgEl, driveId, labelText) {
            const step = Number(imgEl.dataset.fallbackStep || '0');
            if (step === 0) {
                imgEl.dataset.fallbackStep = '1';
                imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
            } else if (step === 1) {
                imgEl.dataset.fallbackStep = '2';
                imgEl.src = 'https://placehold.co/600x450/0B3D91/FFFFFF?text=' + encodeURIComponent(labelText || 'VAN TAI DA NANG');
            }
        }

        /**
         * Danh sách sản phẩm / gói dịch vụ chuẩn thực tế tại Đà Nẵng
         * Sử dụng chính xác hình ảnh Google Drive người dùng đã cung cấp
         */
        const SERVICES_DATA = [
            {
                id: 'dv-xe-tai-500kg',
                category: 'xe-tai',
                categoryLabel: 'Thuê xe tải chở đồ',
                title: 'Thuê xe tải chở đồ 500kg – 1 tấn nội thành Đà Nẵng',
                oldPrice: 250000,
                salePrice: 200000,
                discountPercent: 20,
                unit: '/ chuyến',
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I'
            },
            {
                id: 'dv-chuyen-tro-az',
                category: 'chuyen-tro-tron-goi',
                categoryLabel: 'Chuyển trọ trọn gói (A-Z)',
                title: 'Chuyển trọ trọn gói (A-Z) bao gồm xe tải & bốc xếp',
                oldPrice: 650000,
                salePrice: 550000,
                discountPercent: 15,
                unit: '/ gói',
                driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0'
            },
            {
                id: 'dv-chuyen-tro-sv',
                category: 'chuyen-tro-sinh-vien',
                categoryLabel: 'Chuyển phòng trọ sinh viên',
                title: 'Chuyển phòng trọ sinh viên (Giá rẻ) ưu đãi Đà Nẵng',
                oldPrice: 350000,
                salePrice: 280000,
                discountPercent: 20,
                unit: '/ chuyến',
                driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt'
            },
            {
                id: 'dv-chuyen-nha',
                category: 'chuyen-nha',
                categoryLabel: 'Chuyển nhà / Chung cư',
                title: 'Chuyển nhà / Căn hộ chung cư trọn gói an toàn',
                oldPrice: 1250000,
                salePrice: 990000,
                discountPercent: 21,
                unit: '/ gói',
                driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n'
            },
            {
                id: 'dv-van-phong',
                category: 'chuyen-van-phong',
                categoryLabel: 'Chuyển văn phòng nhỏ',
                title: 'Chuyển văn phòng nhỏ, bàn ghế & hồ sơ nhanh gọn',
                oldPrice: 1500000,
                salePrice: 1200000,
                discountPercent: 20,
                unit: '/ gói',
                driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN'
            },
            {
                id: 'dv-boc-xep',
                category: 'boc-xep',
                categoryLabel: 'Bốc xếp / Tháo lắp nội thất',
                title: 'Dịch vụ bốc xếp / Tháo lắp giường tủ, nội thất',
                oldPrice: 220000,
                salePrice: 180000,
                discountPercent: 18,
                unit: '/ người',
                driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D'
            },
            {
                id: 'dv-xe-tai-15t',
                category: 'xe-tai',
                categoryLabel: 'Thuê xe tải chở đồ',
                title: 'Thuê xe tải 1.5 tấn – 2 tấn chở hàng nội thành & đi tỉnh',
                oldPrice: 420000,
                salePrice: 350000,
                discountPercent: 17,
                unit: '/ chuyến',
                driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I'
            },
            {
                id: 'dv-chuyen-tro-gia-dinh',
                category: 'chuyen-tro-tron-goi',
                categoryLabel: 'Chuyển trọ trọn gói (A-Z)',
                title: 'Gói chuyển trọ nhiều đồ (tủ lạnh, máy giặt, nệm) A-Z',
                oldPrice: 850000,
                salePrice: 720000,
                discountPercent: 15,
                unit: '/ gói',
                driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0'
            }
        ];

        /**
         * Dữ liệu chi tiết 3 bài viết tin tức
         */
        const ARTICLES_DATA = [
            {
                title: 'Kinh nghiệm thuê xe tải chuyển phòng trọ sinh viên Đà Nẵng siêu tiết kiệm',
                driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
                paragraphs: [
                    'Khi chuyển phòng trọ tại khu vực Hòa Khánh, Liên Chiểu, Hải Châu hay Ngũ Hành Sơn, việc tự chở nhiều chuyến bằng xe máy thường tốn nhiều công sức và dễ hư hỏng đồ điện tử.',
                    'Để tiết kiệm tối đa chi phí, các bạn sinh viên nên đóng gói sẵn quần áo, sách vở vào thùng carton hoặc bao tải gọn gàng trước khi xe đến. Với lượng đồ 1-2 người ở, xe tải 500kg là lựa chọn tối ưu với giá chỉ từ 200.000đ – 280.000đ.',
                    'Ngoài ra, hãy đặt xe trước 3-5 tiếng qua hotline 0974.777.076 để Vận Tải Đà Nẵng sắp xếp xe gần khu vực bạn nhất, tránh giờ cao điểm và không phát sinh phí chờ.'
                ]
            },
            {
                title: 'Hướng dẫn bọc lót tủ lạnh, máy giặt và đồ dễ vỡ an toàn khi chuyển nhà',
                driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
                paragraphs: [
                    'Tủ lạnh cần được rút nguồn điện ít nhất 4 – 6 tiếng trước khi vận chuyển để xả hết nước đọng và ổn định gas. Khi di chuyển lên xe tải, luôn giữ tủ lạnh đứng thẳng hoặc nghiêng không quá 45 độ.',
                    'Với máy giặt, cần khóa van cấp nước, xả sạch nước trong ống và cố định lồng giặt cẩn thận. Các món đồ gỗ, kính và tivi nên được bọc bằng màng PE kết hợp bìa carton nhiều lớp ở 4 góc.',
                    'Nếu sử dụng gói chuyển nhà / chung cư trọn gói tại vantaidanang.com, đội ngũ nhân viên sẽ chuẩn bị đầy đủ vật tư bọc lót và dụng cụ tháo lắp chuyên dụng.'
                ]
            },
            {
                title: 'Cập nhật khung giờ lưu thông xe tải và quy định chuyển đồ chung cư Đà Nẵng',
                driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
                paragraphs: [
                    'Tại các tuyến phố trung tâm Đà Nẵng, xe tải nhỏ từ 500kg đến 1.5 tấn có lợi thế di chuyển linh hoạt vào nhiều khung giờ và dễ dàng vào hẻm rộng. Tuy nhiên, vào giờ cao điểm sáng (6h30 – 8h30) và chiều (16h30 – 18h30), nên ưu tiên khung giờ giữa buổi hoặc buổi tối để vận chuyển nhanh nhất.',
                    'Đối với căn hộ chung cư, quý khách nên đăng ký trước giấy vận chuyển và lịch sử dụng thang máy hàng với Ban quản lý tòa nhà tối thiểu 1 ngày để xe tải vào hầm hoặc sảnh thuận lợi, tiết kiệm thời gian bốc xếp.'
                ]
            }
        ];

        // Trạng thái ứng dụng
        let activeCategory = 'all';
        let activeSearch = '';
        let cart = [];

        /**
         * Định dạng tiền tệ Việt Nam chuẩn Flatsome
         */
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        /**
         * Hiển thị thông báo Toast gọn đẹp (không dùng alert)
         */
        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            const text = document.getElementById('toastMessage');
            text.textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 3000);
        }

        /**
         * Render danh sách sản phẩm / dịch vụ chuẩn giao diện Flatsome
         * - 2 cột trên mobile
         * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không mất chữ
         * - % giảm giá ở góc trên bên trái
         * - Giá gạch ngang & giá ưu đãi nổi bật
         */
        function renderProducts() {
            const grid = document.getElementById('serviceProductGrid');
            const emptyBox = document.getElementById('noSearchResult');

            const filtered = SERVICES_DATA.filter(item => {
                const matchCat = activeCategory === 'all' || item.category === activeCategory;
                const q = activeSearch.trim().toLowerCase();
                const matchSearch = !q ||
                    item.title.toLowerCase().includes(q) ||
                    item.categoryLabel.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                grid.innerHTML = '';
                emptyBox.classList.remove('hidden');
                return;
            }

            emptyBox.classList.add('hidden');
            grid.innerHTML = filtered.map(item => `
                <div class="flatsome-product-card rounded-lg overflow-hidden flex flex-col">
                    <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <!-- % giảm giá góc trái bên trên chuẩn Flatsome -->
                        <span class="flatsome-sale-badge">-${item.discountPercent}%</span>
                        <img
                            src="https://lh3.googleusercontent.com/d/${item.driveId}=w800"
                            alt="${item.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleDriveImageError(this, '${item.driveId}', '${item.categoryLabel}')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] uppercase tracking-wide text-slate-400 font-semibold mb-1 break-words">${item.categoryLabel}</p>
                            <!-- Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đủ chữ, không bị tràn -->
                            <h3 class="text-[12px] sm:text-[13.5px] font-medium text-slate-800 leading-snug mb-2 break-words">
                                ${item.title}
                            </h3>
                        </div>

                        <div>
                            <!-- Giá gốc & giá giảm chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                                <del class="text-[11px] sm:text-[12px] text-slate-400 font-normal">${formatVND(item.oldPrice)}</del>
                                <ins class="no-underline text-[13px] sm:text-[14.5px] font-bold text-brand-accent">${formatVND(item.salePrice)}</ins>
                                <span class="text-[10.5px] text-slate-500">${item.unit}</span>
                            </div>

                            <button
                                type="button"
                                onclick="addToCart('${item.id}')"
                                class="w-full py-1.5 sm:py-2 px-2 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-[12px] font-bold uppercase tracking-wide transition"
                            >
                                <i class="fa-solid fa-cart-plus mr-1"></i>Đặt dịch vụ
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        /**
         * Lọc theo danh mục dịch vụ
         */
        function filterByCategory(catKey) {
            activeCategory = catKey;
            document.querySelectorAll('.cat-filter-btn').forEach(btn => {
                const isSelected = btn.dataset.cat === catKey;
                btn.className = isSelected
                    ? 'cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-brand-primary text-white transition whitespace-nowrap'
                    : 'cat-filter-btn px-3 py-1.5 rounded text-[11.5px] sm:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary transition whitespace-nowrap';
            });
            renderProducts();
        }

        function resetFilters() {
            activeCategory = 'all';
            activeSearch = '';
            document.getElementById('searchInput').value = '';
            filterByCategory('all');
        }

        /**
         * Chuyển Tab Bảng Giá
         */
        function switchPriceTab(tabId) {
            document.querySelectorAll('.price-tab-content').forEach(el => {
                el.classList.add('hidden');
            });
            const target = document.getElementById(tabId);
            if (target) target.classList.remove('hidden');

            document.querySelectorAll('.price-tab-btn').forEach(btn => {
                const isActive = btn.dataset.priceTab === tabId;
                btn.className = isActive
                    ? 'price-tab-btn px-3.5 py-2 rounded-md text-[12px] md:text-[13px] font-bold bg-brand-primary text-white shadow-sm transition'
                    : 'price-tab-btn px-3.5 py-2 rounded-md text-[12px] md:text-[13px] font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition';
            });
        }

        /**
         * Quản lý Giỏ hàng Flatsome
         */
        function addToCart(serviceId) {
            const service = SERVICES_DATA.find(s => s.id === serviceId);
            if (!service) return;
            const existing = cart.find(c => c.id === serviceId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...service, qty: 1 });
            }
            updateCartUI();
            showToast('Đã thêm "' + service.title + '" vào giỏ dịch vụ.');
        }

        function changeCartQty(serviceId, delta) {
            const idx = cart.findIndex(c => c.id === serviceId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const countBadge = document.getElementById('cartCountBadge');
            const listEl = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalText');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalAmount = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

            countBadge.textContent = totalQty;
            totalEl.textContent = formatVND(totalAmount);

            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-10 text-slate-400">
                        <i class="fa-solid fa-bag-shopping text-3xl mb-2"></i>
                        <p class="text-xs">Chưa có dịch vụ nào trong giỏ.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img
                        src="https://lh3.googleusercontent.com/d/${item.driveId}=w300"
                        alt="${item.title}"
                        class="w-16 h-14 object-cover rounded shrink-0"
                        onerror="handleDriveImageError(this, '${item.driveId}', 'DV')"
                    >
                    <div class="flex-1 min-w-0">
                        <p class="text-[12px] font-semibold text-slate-800 leading-snug mb-1">${item.title}</p>
                        <p class="text-[12px] font-bold text-brand-accent mb-1.5">${formatVND(item.salePrice)}</p>
                        <div class="flex items-center gap-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCart() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        function proceedToQuoteFromCart() {
            closeCart();
            if (cart.length > 0) {
                const summary = cart.map(c => c.title + ' (x' + c.qty + ')').join(', ');
                document.getElementById('qNote').value = 'Dịch vụ đã chọn: ' + summary;
            }
            document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
            showToast('Vui lòng điền số điện thoại để nhân viên báo giá nhanh!');
        }

        /**
         * Điều khiển Menu Dropdown trên điện thoại
         */
        function toggleMobileMenu() {
            const panel = document.getElementById('mobileDropdownPanel');
            const chevron = document.getElementById('mobileMenuChevron');
            const toggleBtn = document.getElementById('mobileMenuToggle');
            const isHidden = panel.classList.contains('hidden');
            panel.classList.toggle('hidden');
            chevron.classList.toggle('rotate-180', isHidden);
            toggleBtn.setAttribute('aria-expanded', String(isHidden));
        }

        function closeMobileMenu() {
            const panel = document.getElementById('mobileDropdownPanel');
            const chevron = document.getElementById('mobileMenuChevron');
            const toggleBtn = document.getElementById('mobileMenuToggle');
            panel.classList.add('hidden');
            chevron.classList.remove('rotate-180');
            toggleBtn.setAttribute('aria-expanded', 'false');
        }

        function toggleMobileSubmenu(listId, iconId) {
            const list = document.getElementById(listId);
            const icon = document.getElementById(iconId);
            const isHidden = list.classList.contains('hidden');
            list.classList.toggle('hidden');
            icon.classList.toggle('rotate-180', isHidden);
        }

        /**
         * Banner Slider tự động trượt sang phải mỗi 3 giây (3000ms)
         */
        let currentSlide = 0;
        const totalSlides = 2;
        let bannerInterval = null;

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('bannerTrack');
            track.style.transform = 'translateX(-' + (currentSlide * 50) + '%)';

            document.querySelectorAll('.banner-dot').forEach((dot, i) => {
                if (i === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/45');
                    dot.classList.add('w-6', 'bg-white');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2.5', 'bg-white/45');
                }
            });
        }

        function startBannerAutoSlide() {
            clearInterval(bannerInterval);
            bannerInterval = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000);
        }

        /**
         * Modal xem chi tiết tin tức
         */
        function openArticleModal(index) {
            const article = ARTICLES_DATA[index];
            if (!article) return;
            document.getElementById('modalArticleTitle').textContent = article.title;
            const img = document.getElementById('modalArticleImg');
            img.dataset.fallbackStep = '0';
            img.src = 'https://lh3.googleusercontent.com/d/' + article.driveId + '=w1000';
            img.alt = article.title;
            img.onerror = function() {
                handleDriveImageError(this, article.driveId, 'TIN TUC');
            };
            document.getElementById('modalArticleBody').innerHTML = article.paragraphs
                .map(p => '<p>' + p + '</p>')
                .join('');
            document.getElementById('articleModal').classList.remove('hidden');
        }

        function closeArticleModal() {
            document.getElementById('articleModal').classList.add('hidden');
        }

        /**
         * Khởi tạo toàn bộ sự kiện khi tải xong trang
         */
        window.onload = function() {
            renderProducts();
            updateCartUI();
            startBannerAutoSlide();

            // Nút điều hướng banner
            document.getElementById('bannerPrev').addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startBannerAutoSlide();
            });
            document.getElementById('bannerNext').addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startBannerAutoSlide();
            });
            document.querySelectorAll('.banner-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(Number(dot.dataset.slide));
                    startBannerAutoSlide();
                });
            });

            // Hỗ trợ vuốt cảm ứng banner trên điện thoại
            let touchStartX = 0;
            const sliderEl = document.getElementById('heroBannerSlider');
            sliderEl.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', (e) => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                    startBannerAutoSlide();
                }
            }, { passive: true });

            // Sự kiện menu mobile & giỏ hàng
            document.getElementById('mobileMenuToggle').addEventListener('click', toggleMobileMenu);
            document.getElementById('openCartBtn').addEventListener('click', openCart);
            document.getElementById('closeCartBtn').addEventListener('click', closeCart);
            document.getElementById('cartOverlay').addEventListener('click', closeCart);

            // Sự kiện click mở dropdown trên desktop (bổ trợ cho thiết bị cảm ứng màn lớn)
            document.querySelectorAll('.desktop-dropdown-trigger').forEach(trigger => {
                trigger.addEventListener('click', (e) => {
                    e.stopPropagation();
                    const parent = trigger.closest('.desktop-nav-item');
                    const wasOpen = parent.classList.contains('open');
                    document.querySelectorAll('.desktop-nav-item').forEach(i => i.classList.remove('open'));
                    if (!wasOpen) parent.classList.add('open');
                });
            });
            document.addEventListener('click', () => {
                document.querySelectorAll('.desktop-nav-item').forEach(i => i.classList.remove('open'));
            });

            // Tìm kiếm dịch vụ trên header
            document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
                e.preventDefault();
                activeSearch = document.getElementById('searchInput').value;
                renderProducts();
                document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
            });

            // Đóng modal bài viết khi bấm ra ngoài
            document.getElementById('articleModal').addEventListener('click', (e) => {
                if (e.target.id === 'articleModal') closeArticleModal();
            });

            // Xử lý gửi form yêu cầu & báo giá
            document.getElementById('quoteRequestForm').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                if (!name || !phone) {
                    showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại!');
                    return;
                }
                showToast('Đã gửi yêu cầu thành công! Tổng đài 0974.777.076 sẽ liên hệ báo giá ngay.');
                e.target.reset();
            });
        };
    </script>
</body>
</html>
