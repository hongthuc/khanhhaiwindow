<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>CÔNG TY TNHH KHÁNH HẢI WINDOW | Cửa Nhôm Xingfa & Nhôm Kính Đà Nẵng</title>
  <meta name="description" content="CÔNG TY TNHH KHÁNH HẢI WINDOW - Chuyên thi công lắp đặt Cửa nhôm Xingfa, Cửa kính cường lực, Cửa nhựa lõi thép, Cửa tự động, Cầu thang kính, Kính ốp bếp, Phòng tắm kính tại Đà Nẵng. Hotline: 0917.087.087.">

  <!-- Meta Thumbnail (Ảnh đại diện là Logo công ty khi chia sẻ link trên Zalo, Facebook) -->
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="CÔNG TY TNHH KHÁNH HẢI WINDOW">
  <meta property="og:title" content="CÔNG TY TNHH KHÁNH HẢI WINDOW - Cửa Nhôm Xingfa Đà Nẵng">
  <meta property="og:description" content="Đơn vị thi công Cửa nhôm Xingfa chính hãng, Cửa kính cường lực, Cửa nhựa lõi thép uy tín tại Đà Nẵng. Địa chỉ: 149 Lê Đình Kỵ, Cẩm Lệ, Tp.Đà Nẵng. Hotline: 0917.087.087">
  <meta property="og:url" content="https://khanhhaiwindow.com">
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo=w1000">
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo=w1000">
  <meta property="og:image:alt" content="Logo CÔNG TY TNHH KHÁNH HẢI WINDOW">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="CÔNG TY TNHH KHÁNH HẢI WINDOW - khanhhaiwindow.com">
  <meta name="twitter:description" content="Thi công Cửa nhôm Xingfa, Cửa kính cường lực, Cầu thang kính, Phòng tắm kính tại Đà Nẵng. Hotline: 0917.087.087">
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo=w1000">
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo=w256">

  <!-- Google Fonts: Inter & Roboto (Tương thích Flatsome) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#0b4a8b',
              dark: '#073566',
              light: '#1466b8',
              soft: '#eef5fc',
            },
            accent: {
              DEFAULT: '#d9232d',
              dark: '#b31922',
              gold: '#e89b10',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Thiết lập chuẩn Flatsome, chống tràn viền & lệch phải tuyệt đối */
    :root {
      --kh-primary: #0b4a8b;
      --kh-primary-dark: #073566;
      --kh-primary-light: #1466b8;
      --kh-accent: #d9232d;
      --kh-bg-soft: #f5f8fc;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #1e293b;
      background-color: #ffffff;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính = 95% kích thước màn hình */
    .kh-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .kh-container {
        width: 95%;
        max-width: 95%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* Flatsome Section Title Style (Dễ dựng lại bằng UX Builder Title) */
    .flatsome-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 1.5rem;
    }

    .flatsome-title::before,
    .flatsome-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background: linear-gradient(90deg, transparent, #cbd5e1);
      max-width: 180px;
    }

    .flatsome-title::after {
      background: linear-gradient(270deg, transparent, #cbd5e1);
    }

    /* Dropdown Menu Desktop mượt mà chuẩn Flatsome */
    .nav-dropdown {
      position: relative;
    }

    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
    }

    .nav-dropdown:hover .nav-dropdown-menu,
    .nav-dropdown:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Banner Slider - 2 banner kích thước bằng nhau tuyệt đối, không cắt chữ */
    .banner-track {
      display: grid;
      grid-template-columns: 1fr;
    }

    .banner-slide {
      grid-area: 1 / 1 / 2 / 2;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.6s ease, visibility 0.6s ease;
      pointer-events: none;
    }

    .banner-slide.active {
      opacity: 1;
      visibility: visible;
      pointer-events: auto;
      z-index: 2;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes kh-ring {
      0%, 100% { transform: rotate(0deg) scale(1); }
      10% { transform: rotate(-12deg) scale(1.06); }
      20% { transform: rotate(12deg) scale(1.06); }
      30% { transform: rotate(-10deg) scale(1.04); }
      40% { transform: rotate(10deg) scale(1.04); }
      50% { transform: rotate(0deg) scale(1); }
    }

    .animate-ring {
      animation: kh-ring 2.2s infinite ease-in-out;
    }

    /* Thanh cuộn đẹp cho thanh danh mục phụ nếu cần */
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

  <!-- ====================================================================== -->
  <!-- HEADER: HÀNG TRÊN (LOGO GỌN NHỎ + TÌM KIẾM + GIỎ HÀNG) | KHÔNG NÚT GỌI -->
  <!-- ====================================================================== -->
  <header id="top" class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- Top Info Strip gọn nhẹ -->
    <div class="bg-brand-dark text-white text-[11px] sm:text-xs py-1.5 w-full">
      <div class="kh-container flex items-center justify-between gap-2">
        <div class="flex items-center gap-2 min-w-0">
          <i class="fa-solid fa-location-dot text-amber-400 shrink-0"></i>
          <span class="truncate">149 Lê Đình Kỵ, Cẩm Lệ, Tp.Đà Nẵng</span>
        </div>
        <div class="hidden sm:flex items-center gap-4 shrink-0">
          <span><i class="fa-regular fa-clock text-amber-400 mr-1"></i>Làm việc: 07:30 - 21:00 (T2 - CN)</span>
          <span><i class="fa-solid fa-globe text-amber-400 mr-1"></i>khanhhaiwindow.com</span>
        </div>
      </div>
    </div>

    <!-- HÀNG 1 HEADER: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng -->
    <div class="bg-white py-2.5 sm:py-3 w-full">
      <div class="kh-container flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút Menu Mobile (chỉ hiện trên điện thoại/tablet) -->
        <button
          id="mobile-menu-btn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand hover:bg-brand-soft shrink-0 transition"
        >
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Logo gọn nhỏ -->
        <a href="#top" class="flex items-center gap-2 shrink-0 group">
          <img
            src="https://lh3.googleusercontent.com/d/1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo=w400"
            alt="Logo CÔNG TY TNHH KHÁNH HẢI WINDOW"
            class="h-10 sm:h-12 w-auto max-w-[130px] sm:max-w-[165px] object-contain"
            onerror="handleImgError(this, '1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo', 'KHÁNH HẢI WINDOW')"
          >
          <div class="hidden xl:flex flex-col leading-tight">
            <span class="text-sm font-extrabold text-brand tracking-tight">KHÁNH HẢI WINDOW</span>
            <span class="text-[11px] font-medium text-slate-500">Nhôm Kính &amp; Cửa Xingfa Đà Nẵng</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm (giống web mẫu Flatsome) -->
        <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-4">
          <div class="flex items-center w-full border border-slate-300 rounded-lg overflow-hidden bg-slate-50 focus-within:border-brand focus-within:bg-white transition">
            <select
              id="header-category-select"
              aria-label="Chọn danh mục tìm kiếm"
              class="hidden md:block bg-slate-100 text-slate-700 text-xs font-medium px-2.5 py-2.5 border-r border-slate-200 focus:outline-none cursor-pointer max-w-[140px]"
            >
              <option value="all">Tất cả danh mục</option>
              <option value="cua-nhom-xingfa">Cửa nhôm Xingfa</option>
              <option value="cua-nhua-loi-thep">Cửa nhựa lõi thép</option>
              <option value="cua-kinh-tu-dong">Cửa kính tự động</option>
              <option value="cau-thang-kinh">Cầu thang kính</option>
              <option value="kinh-op-bep">Kính ốp bếp</option>
              <option value="phong-tam-kinh">Phòng tắm kính</option>
            </select>
            <input
              id="header-search-input"
              type="text"
              placeholder="Tìm cửa nhôm Xingfa, kính cường lực..."
              class="w-full min-w-0 bg-transparent px-3 py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none"
            >
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="bg-brand hover:bg-brand-dark text-white px-3 sm:px-4 py-2 sm:py-2.5 text-sm transition shrink-0 flex items-center justify-center"
            >
              <i class="fa-solid fa-magnifying-glass"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng (không có nút gọi ngay trên header) -->
        <button
          id="open-cart-btn"
          type="button"
          class="flex items-center gap-2 px-3 sm:px-4 py-2 rounded-lg border border-brand/25 bg-brand-soft hover:bg-brand hover:text-white text-brand font-semibold text-xs sm:text-sm transition shrink-0"
        >
          <div class="relative">
            <i class="fa-solid fa-cart-shopping text-base"></i>
            <span
              id="cart-count-badge"
              class="absolute -top-2 -right-2.5 bg-accent text-white text-[10px] font-bold w-4 h-4 rounded-full flex items-center justify-center"
            >0</span>
          </div>
          <span class="hidden sm:inline">Giỏ hàng</span>
        </button>
      </div>
    </div>

    <!-- HÀNG 2 HEADER: THANH DANH MỤC (Viết liền trên 1 hàng trên máy tính, chữ nhỏ gọn, không xuống dòng) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand text-white w-full border-t border-white/10">
      <div class="kh-container">
        <ul class="flex items-center justify-between flex-nowrap w-full py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#top" class="block px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown: Cửa nhôm xingfa (1 -> 5 cánh) -->
          <li class="nav-dropdown shrink-0">
            <a
              href="#san-pham"
              onclick="filterProductsByCategory('cua-nhom-xingfa')"
              class="flex items-center gap-1 px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition"
            >
              <span>Cửa nhôm xingfa</span>
              <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-56 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 list-none">
              <li><a href="#san-pham" onclick="filterProductsByKeyword('1 cánh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 1 cánh</a></li>
              <li><a href="#san-pham" onclick="filterProductsByKeyword('2 cánh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 2 cánh</a></li>
              <li><a href="#san-pham" onclick="filterProductsByKeyword('3 cánh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 3 cánh</a></li>
              <li><a href="#san-pham" onclick="filterProductsByKeyword('4 cánh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 4 cánh</a></li>
              <li><a href="#san-pham" onclick="filterProductsByKeyword('xếp trượt')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa 5 cánh</a></li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#danh-muc" class="block px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition">
              Cửa kính cường lực
            </a>
          </li>

          <!-- Dropdown: Sản phẩm (6 danh mục) -->
          <li class="nav-dropdown shrink-0">
            <a
              href="#san-pham"
              onclick="filterProductsByCategory('all')"
              class="flex items-center gap-1 px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition"
            >
              <span>Sản phẩm</span>
              <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-56 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50 list-none">
              <li><a href="#san-pham" onclick="filterProductsByCategory('cua-nhom-xingfa')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa nhôm xingfa</a></li>
              <li><a href="#san-pham" onclick="filterProductsByCategory('cua-nhua-loi-thep')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa nhựa lõi thép</a></li>
              <li><a href="#san-pham" onclick="filterProductsByCategory('cua-kinh-tu-dong')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cửa kính tự động</a></li>
              <li><a href="#san-pham" onclick="filterProductsByCategory('cau-thang-kinh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Cầu thang kính</a></li>
              <li><a href="#san-pham" onclick="filterProductsByCategory('kinh-op-bep')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Kính ốp bếp</a></li>
              <li><a href="#san-pham" onclick="filterProductsByCategory('phong-tam-kinh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap transition">Phòng tắm kính</a></li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#cong-trinh" class="block px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition">
              Công trình
            </a>
          </li>
          <li class="shrink-0">
            <a href="#bao-gia" class="block px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition">
              Báo giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2 xl:px-3 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn ngang tiện lợi trên điện thoại (hiển thị đẹp, gọn) -->
    <div class="lg:hidden bg-brand text-white w-full border-t border-white/10">
      <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-3 py-2">
        <a href="#top" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/15">Trang chủ</a>
        <a href="#gioi-thieu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Giới thiệu</a>
        <a href="#san-pham" onclick="filterProductsByCategory('cua-nhom-xingfa')" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Cửa nhôm xingfa</a>
        <a href="#danh-muc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Cửa kính cường lực</a>
        <a href="#san-pham" onclick="filterProductsByCategory('all')" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Sản phẩm</a>
        <a href="#cong-trinh" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Công trình</a>
        <a href="#bao-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Báo giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ====================================================================== -->
  <!-- MOBILE DRAWER MENU (Danh mục đầy đủ có menu con xổ xuống trên điện thoại) -->
  <!-- ====================================================================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden">
    <div class="w-[82%] max-w-xs h-full bg-white shadow-2xl flex flex-col overflow-y-auto">
      <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand text-white">
        <span class="font-bold text-sm uppercase">Danh mục Khánh Hải</span>
        <button id="close-mobile-menu" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <ul class="p-3 space-y-1 text-sm font-medium text-slate-700 list-none m-0">
        <li><a href="#top" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand">Trang chủ</a></li>
        <li><a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand">Giới thiệu</a></li>
        <li>
          <button type="button" onclick="toggleSubmenu('mob-sub-xingfa')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-medium">
            <span>Cửa nhôm xingfa</span>
            <i class="fa-solid fa-chevron-down text-xs"></i>
          </button>
          <ul id="mob-sub-xingfa" class="hidden pl-5 pr-2 py-1 space-y-1 text-xs text-slate-600 list-none">
            <li><a href="#san-pham" onclick="filterProductsByKeyword('1 cánh'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa nhôm xingfa 1 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('2 cánh'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa nhôm xingfa 2 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('3 cánh'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa nhôm xingfa 3 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('4 cánh'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa nhôm xingfa 4 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('xếp trượt'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa nhôm xingfa 5 cánh</a></li>
          </ul>
        </li>
        <li><a href="#danh-muc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand">Cửa kính cường lực</a></li>
        <li>
          <button type="button" onclick="toggleSubmenu('mob-sub-sp')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand font-medium">
            <span>Sản phẩm</span>
            <i class="fa-solid fa-chevron-down text-xs"></i>
          </button>
          <ul id="mob-sub-sp" class="hidden pl-5 pr-2 py-1 space-y-1 text-xs text-slate-600 list-none">
            <li><a href="#san-pham" onclick="filterProductsByCategory('cua-nhom-xingfa'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa nhôm xingfa</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('cua-nhua-loi-thep'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa nhựa lõi thép</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('cua-kinh-tu-dong'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cửa kính tự động</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('cau-thang-kinh'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Cầu thang kính</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('kinh-op-bep'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Kính ốp bếp</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('phong-tam-kinh'); closeMobileMenu();" class="block py-2 hover:text-brand">+ Phòng tắm kính</a></li>
          </ul>
        </li>
        <li><a href="#cong-trinh" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand">Công trình</a></li>
        <li><a href="#bao-gia" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand">Báo giá</a></li>
        <li><a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand">Tin tức</a></li>
        <li><a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-soft hover:text-brand">Liên hệ</a></li>
      </ul>
    </div>
  </div>

  <!-- ====================================================================== -->
  <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (KÍCH THƯỚC BẰNG NHAU) -->
  <!-- Chữ & ảnh nằm gọn hoàn toàn bên trong, cách xa viền, không mất chữ     -->
  <!-- ====================================================================== -->
  <section class="py-3 sm:py-4 bg-slate-50 w-full">
    <div class="kh-container">
      <div id="hero-slider" class="relative rounded-xl overflow-hidden shadow-md border border-slate-200 bg-brand-dark">
        <div class="banner-track">

          <!-- BANNER 1 -->
          <div class="banner-slide active bg-gradient-to-br from-[#073566] via-[#0b4a8b] to-[#1362b5] text-white">
            <div class="px-8 sm:px-14 md:px-20 py-8 sm:py-12 md:py-14 grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
              <div class="md:col-span-7 space-y-3 sm:space-y-4">
                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-amber-300">
                  CÔNG TY TNHH KHÁNH HẢI WINDOW — ĐÀ NẴNG
                </p>
                <h1 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                  Cửa Nhôm Xingfa Nhập Khẩu Chính Hãng Tem Đỏ Quảng Đông
                </h1>
                <p class="text-xs sm:text-sm md:text-base text-blue-100 leading-relaxed max-w-xl">
                  Thiết kế, sản xuất và thi công trọn gói cửa nhôm kính cao cấp, phụ kiện Kinlong đồng bộ, cách âm cách nhiệt bền đẹp cho mọi công trình tại Đà Nẵng.
                </p>
                <div class="pt-2 flex flex-wrap gap-3">
                  <a href="#bao-gia" class="inline-flex items-center gap-2 bg-accent hover:bg-accent-dark text-white font-semibold text-xs sm:text-sm px-5 py-2.5 rounded-lg shadow transition">
                    <i class="fa-solid fa-file-invoice-dollar"></i>
                    <span>Nhận báo giá ngay</span>
                  </a>
                  <a href="#san-pham" class="inline-flex items-center gap-2 bg-white/15 hover:bg-white/25 text-white font-semibold text-xs sm:text-sm px-5 py-2.5 rounded-lg border border-white/30 transition">
                    <span>Xem mẫu cửa</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                  </a>
                </div>
              </div>
              <div class="md:col-span-5 flex justify-center">
                <div class="w-full max-w-[360px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-lg bg-white">
                  <img
                    src="https://lh3.googleusercontent.com/d/1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX=w1000"
                    alt="Thi công cửa nhôm Xingfa Khánh Hải Window"
                    class="w-full h-full object-cover"
                    onerror="handleImgError(this, '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX', 'Cửa Nhôm Xingfa Đà Nẵng')"
                  >
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="banner-slide bg-gradient-to-br from-[#0b3b6e] via-[#0e569e] to-[#08305c] text-white">
            <div class="px-8 sm:px-14 md:px-20 py-8 sm:py-12 md:py-14 grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
              <div class="md:col-span-7 space-y-3 sm:space-y-4">
                <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-amber-300">
                  GIẢI PHÁP NHÔM KÍNH TOÀN DIỆN — BẢO HÀNH DÀI HẠN
                </p>
                <h2 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                  Thi Công Cửa Kính Cường Lực, Phòng Tắm Kính &amp; Cầu Thang Kính
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-blue-100 leading-relaxed max-w-xl">
                  Đội ngũ kỹ thuật hơn 10 năm kinh nghiệm. Khảo sát tận nơi miễn phí tại Đà Nẵng, thi công đúng tiến độ cho khách sạn, resort, biệt thự và nhà phố.
                </p>
                <div class="pt-2 flex flex-wrap gap-3">
                  <a href="#cong-trinh" class="inline-flex items-center gap-2 bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold text-xs sm:text-sm px-5 py-2.5 rounded-lg shadow transition">
                    <i class="fa-solid fa-building"></i>
                    <span>Xem công trình tiêu biểu</span>
                  </a>
                  <a href="tel:0917087087" class="inline-flex items-center gap-2 bg-white/15 hover:bg-white/25 text-white font-semibold text-xs sm:text-sm px-5 py-2.5 rounded-lg border border-white/30 transition">
                    <i class="fa-solid fa-phone"></i>
                    <span>0917.087.087</span>
                  </a>
                </div>
              </div>
              <div class="md:col-span-5 flex justify-center">
                <div class="w-full max-w-[360px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-lg bg-white">
                  <img
                    src="https://lh3.googleusercontent.com/d/1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ=w1000"
                    alt="Công trình khách sạn Resort Khánh Hải Window"
                    class="w-full h-full object-cover"
                    onerror="handleImgError(this, '1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ', 'Dự Án Nhôm Kính Đà Nẵng')"
                  >
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút điều hướng slider trái/phải gọn sát viền an toàn -->
        <button
          id="banner-prev"
          type="button"
          aria-label="Banner trước"
          class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          id="banner-next"
          type="button"
          aria-label="Banner tiếp theo"
          class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo 2 banner -->
        <div class="absolute bottom-3 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" aria-label="Chuyển tới banner 1" class="banner-dot w-6 h-2 rounded-full bg-white transition-all"></button>
          <button type="button" onclick="goToSlide(1)" aria-label="Chuyển tới banner 2" class="banner-dot w-2.5 h-2 rounded-full bg-white/50 transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 2: GIỚI THIỆU NGẮN CÔNG TY (Chuẩn cấu trúc web mẫu Flatsome)   -->
  <!-- ====================================================================== -->
  <section id="gioi-thieu" class="py-8 sm:py-10 bg-white w-full">
    <div class="kh-container">
      <div class="bg-brand-soft/60 border border-brand/15 rounded-xl p-5 sm:p-7">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3">
            <h2 class="text-lg sm:text-2xl font-extrabold text-brand uppercase">
              CÔNG TY TNHH KHÁNH HẢI WINDOW — ĐÀ NẴNG
            </h2>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
              <strong>Khánh Hải Window</strong> là đơn vị uy tín hàng đầu trong lĩnh vực tư vấn, thiết kế, sản xuất và thi công lắp đặt các hạng mục nhôm kính cao cấp tại Đà Nẵng và khu vực Miền Trung. Các dòng sản phẩm chủ lực gồm: <strong>Cửa nhôm Xingfa nhập khẩu, Cửa nhựa lõi thép, Cửa kính cường lực, Cửa kính tự động, Cầu thang kính, Kính ốp bếp và Phòng tắm kính</strong>.
            </p>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
              Với phương châm <em>“Uy tín — Chất lượng — Thẩm mỹ bền vững”</em>, chúng tôi cam kết sử dụng vật tư chính hãng 100%, gia công bằng dây chuyền máy móc hiện đại và chế độ bảo hành nhanh chóng, tận tâm.
            </p>
          </div>
          <div class="lg:col-span-5">
            <div class="grid grid-cols-2 gap-3">
              <div class="bg-white rounded-lg p-3.5 text-center border border-slate-200 shadow-sm">
                <div class="text-xl sm:text-2xl font-extrabold text-brand">150+</div>
                <div class="text-[11px] sm:text-xs text-slate-600 font-medium mt-0.5">Dự án hoàn thành</div>
              </div>
              <div class="bg-white rounded-lg p-3.5 text-center border border-slate-200 shadow-sm">
                <div class="text-xl sm:text-2xl font-extrabold text-brand">50+</div>
                <div class="text-[11px] sm:text-xs text-slate-600 font-medium mt-0.5">Kỹ thuật viên lành nghề</div>
              </div>
              <div class="bg-white rounded-lg p-3.5 text-center border border-slate-200 shadow-sm">
                <div class="text-xl sm:text-2xl font-extrabold text-brand">100+</div>
                <div class="text-[11px] sm:text-xs text-slate-600 font-medium mt-0.5">Mẫu cửa chất lượng</div>
              </div>
              <div class="bg-white rounded-lg p-3.5 text-center border border-slate-200 shadow-sm">
                <div class="text-xl sm:text-2xl font-extrabold text-accent">100%</div>
                <div class="text-[11px] sm:text-xs text-slate-600 font-medium mt-0.5">Khách hàng hài lòng</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 3: DANH MỤC SẢN PHẨM (6 Danh mục chuẩn web mẫu, chữ nhỏ gọn)   -->
  <!-- ====================================================================== -->
  <section id="danh-muc" class="py-8 sm:py-10 bg-slate-50 border-y border-slate-200/70 w-full">
    <div class="kh-container">
      <div class="flatsome-title">
        <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase text-center">
          Danh mục sản phẩm
        </h2>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 sm:gap-4">
        <!-- Danh mục 1: Cửa nhôm Xingfa -->
        <a
          href="#san-pham"
          onclick="filterProductsByCategory('cua-nhom-xingfa')"
          class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX=w600"
              alt="Cửa nhôm Xingfa"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleImgError(this, '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX', 'Cửa nhôm Xingfa')"
            >
          </div>
          <div class="p-2.5 text-center">
            <h3 class="text-xs sm:text-[13px] font-bold text-slate-800 group-hover:text-brand uppercase leading-snug">
              Cửa nhôm Xingfa
            </h3>
          </div>
        </a>

        <!-- Danh mục 2: Cửa nhựa lõi thép -->
        <a
          href="#san-pham"
          onclick="filterProductsByCategory('cua-nhua-loi-thep')"
          class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA=w600"
              alt="Cửa nhựa lõi thép"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleImgError(this, '1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA', 'Cửa nhựa lõi thép')"
            >
          </div>
          <div class="p-2.5 text-center">
            <h3 class="text-xs sm:text-[13px] font-bold text-slate-800 group-hover:text-brand uppercase leading-snug">
              Cửa nhựa lõi thép
            </h3>
          </div>
        </a>

        <!-- Danh mục 3: Cửa kính tự động -->
        <a
          href="#san-pham"
          onclick="filterProductsByCategory('cua-kinh-tu-dong')"
          class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ=w600"
              alt="Cửa tự động"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleImgError(this, '1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ', 'Cửa tự động')"
            >
          </div>
          <div class="p-2.5 text-center">
            <h3 class="text-xs sm:text-[13px] font-bold text-slate-800 group-hover:text-brand uppercase leading-snug">
              Cửa tự động
            </h3>
          </div>
        </a>

        <!-- Danh mục 4: Cầu thang kính -->
        <a
          href="#san-pham"
          onclick="filterProductsByCategory('cau-thang-kinh')"
          class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul=w600"
              alt="Cầu thang kính"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleImgError(this, '1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul', 'Cầu thang kính')"
            >
          </div>
          <div class="p-2.5 text-center">
            <h3 class="text-xs sm:text-[13px] font-bold text-slate-800 group-hover:text-brand uppercase leading-snug">
              Cầu thang kính
            </h3>
          </div>
        </a>

        <!-- Danh mục 5: Kính ốp bếp -->
        <a
          href="#san-pham"
          onclick="filterProductsByCategory('kinh-op-bep')"
          class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb=w600"
              alt="Kính ốp bếp"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleImgError(this, '1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb', 'Kính ốp bếp')"
            >
          </div>
          <div class="p-2.5 text-center">
            <h3 class="text-xs sm:text-[13px] font-bold text-slate-800 group-hover:text-brand uppercase leading-snug">
              Kính ốp bếp
            </h3>
          </div>
        </a>

        <!-- Danh mục 6: Phòng tắm kính -->
        <a
          href="#san-pham"
          onclick="filterProductsByCategory('phong-tam-kinh')"
          class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH=w600"
              alt="Phòng tắm kính"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleImgError(this, '1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH', 'Phòng tắm kính')"
            >
          </div>
          <div class="p-2.5 text-center">
            <h3 class="text-xs sm:text-[13px] font-bold text-slate-800 group-hover:text-brand uppercase leading-snug">
              Phòng tắm kính
            </h3>
          </div>
        </a>
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 4: SẢN PHẨM NỔI BẬT (2 CỘT TRÊN MOBILE, GIÁ + GIẢM % GÓC TRÁI) -->
  <!-- ====================================================================== -->
  <section id="san-pham" class="py-8 sm:py-12 bg-white w-full">
    <div class="kh-container">
      <div class="flatsome-title">
        <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase text-center">
          Báo giá cửa nhôm Xingfa &amp; sản phẩm nổi bật
        </h2>
      </div>

      <!-- Bộ lọc danh mục sản phẩm gọn gàng -->
      <div id="product-filter-tabs" class="flex flex-wrap items-center justify-center gap-2 mb-6">
        <button type="button" data-cat="all" onclick="filterProductsByCategory('all')" class="filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-brand bg-brand text-white transition">
          Tất cả
        </button>
        <button type="button" data-cat="cua-nhom-xingfa" onclick="filterProductsByCategory('cua-nhom-xingfa')" class="filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">
          Cửa nhôm Xingfa
        </button>
        <button type="button" data-cat="cua-nhua-loi-thep" onclick="filterProductsByCategory('cua-nhua-loi-thep')" class="filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">
          Cửa nhựa lõi thép
        </button>
        <button type="button" data-cat="cua-kinh-tu-dong" onclick="filterProductsByCategory('cua-kinh-tu-dong')" class="filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">
          Cửa kính tự động
        </button>
        <button type="button" data-cat="cau-thang-kinh" onclick="filterProductsByCategory('cau-thang-kinh')" class="filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">
          Cầu thang kính
        </button>
        <button type="button" data-cat="kinh-op-bep" onclick="filterProductsByCategory('kinh-op-bep')" class="filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">
          Kính ốp bếp
        </button>
        <button type="button" data-cat="phong-tam-kinh" onclick="filterProductsByCategory('phong-tam-kinh')" class="filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">
          Phòng tắm kính
        </button>
      </div>

      <!-- Thông báo kết quả lọc/tìm kiếm nếu có -->
      <div id="search-status-bar" class="hidden mb-4 flex items-center justify-between bg-brand-soft text-brand text-xs sm:text-sm px-4 py-2.5 rounded-lg">
        <span id="search-status-text"></span>
        <button type="button" onclick="resetProductFilters()" class="font-bold underline ml-3 shrink-0">Xem tất cả</button>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột trên tablet, 4 cột trên máy tính -->
      <div id="products-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
        <!-- Dữ liệu sản phẩm được render tự động từ JS -->
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 5: CÁC DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG (6 DỰ ÁN CHÍNH THỨC)        -->
  <!-- ====================================================================== -->
  <section id="cong-trinh" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-200/70 w-full">
    <div class="kh-container">
      <div class="flatsome-title">
        <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase text-center">
          Các dự án nổi bật tại Đà Nẵng
        </h2>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
        <!-- Dự án 1 -->
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ=w800"
              alt="DỰ ÁN KHÁCH SẠN RUBY LIGHT"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ', 'KHÁCH SẠN RUBY LIGHT')"
            >
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <h3 class="text-sm sm:text-[15px] font-bold text-slate-800 group-hover:text-brand leading-snug">
              DỰ ÁN KHÁCH SẠN RUBY LIGHT
            </h3>
            <p class="text-xs text-slate-500 mt-2">
              <i class="fa-solid fa-location-dot text-brand mr-1"></i>Đà Nẵng — Hạng mục: Cửa nhôm Xingfa &amp; Vách kính mặt dựng
            </p>
          </div>
        </article>

        <!-- Dự án 2 -->
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ=w800"
              alt="DỰ ÁN RESORT MỸ SƠN 4 SAO MY SON HERITAGE RESORT & SPA"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ', 'MY SON HERITAGE RESORT')"
            >
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <h3 class="text-sm sm:text-[15px] font-bold text-slate-800 group-hover:text-brand leading-snug">
              DỰ ÁN RESORT MỸ SƠN 4 SAO “MY SON HERITAGE RESORT &amp; SPA”
            </h3>
            <p class="text-xs text-slate-500 mt-2">
              <i class="fa-solid fa-location-dot text-brand mr-1"></i>Khu vực Đà Nẵng - Quảng Nam — Hạng mục: Cửa nhôm kính cao cấp
            </p>
          </div>
        </article>

        <!-- Dự án 3 -->
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1YeuDLiSXUK_Epupq9QiGzM90_EGW3Kfy=w800"
              alt="THI CÔNG DỰ ÁN KHÁCH SẠN GODEN LINE"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '1YeuDLiSXUK_Epupq9QiGzM90_EGW3Kfy', 'KHÁCH SẠN GODEN LINE')"
            >
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <h3 class="text-sm sm:text-[15px] font-bold text-slate-800 group-hover:text-brand leading-snug">
              THI CÔNG DỰ ÁN KHÁCH SẠN GODEN LINE
            </h3>
            <p class="text-xs text-slate-500 mt-2">
              <i class="fa-solid fa-location-dot text-brand mr-1"></i>Đà Nẵng — Hạng mục: Cửa nhôm Xingfa, Phòng tắm kính
            </p>
          </div>
        </article>

        <!-- Dự án 4 -->
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1WRgx-EUIrn8IKFZdpmdv6Z2Xyb7L8_64=w800"
              alt="THI CÔNG DỰ ÁN KHÁCH SẠN JOLIA"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '1WRgx-EUIrn8IKFZdpmdv6Z2Xyb7L8_64', 'KHÁCH SẠN JOLIA')"
            >
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <h3 class="text-sm sm:text-[15px] font-bold text-slate-800 group-hover:text-brand leading-snug">
              THI CÔNG DỰ ÁN KHÁCH SẠN JOLIA
            </h3>
            <p class="text-xs text-slate-500 mt-2">
              <i class="fa-solid fa-location-dot text-brand mr-1"></i>Đà Nẵng — Hạng mục: Hệ cửa đi mở quay &amp; Cửa sổ cách âm
            </p>
          </div>
        </article>

        <!-- Dự án 5 -->
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1-C5bdt4K-PpLX_KqSN6QAR5ULo1WnNzt=w800"
              alt="THI CÔNG DỰ ÁN KHÁCH SẠN SOHO"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '1-C5bdt4K-PpLX_KqSN6QAR5ULo1WnNzt', 'KHÁCH SẠN SOHO')"
            >
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <h3 class="text-sm sm:text-[15px] font-bold text-slate-800 group-hover:text-brand leading-snug">
              THI CÔNG DỰ ÁN KHÁCH SẠN SOHO
            </h3>
            <p class="text-xs text-slate-500 mt-2">
              <i class="fa-solid fa-location-dot text-brand mr-1"></i>Đà Nẵng — Hạng mục: Cửa kính cường lực &amp; Lan can kính
            </p>
          </div>
        </article>

        <!-- Dự án 6 -->
        <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1za_IJpAm850uulT6IuhBsk1THb3LuPuc=w800"
              alt="THI CÔNG DỰ ÁN RAON ĐÀ NẴNG BEACH HOTEL"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '1za_IJpAm850uulT6IuhBsk1THb3LuPuc', 'RAON ĐÀ NẴNG BEACH HOTEL')"
            >
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <h3 class="text-sm sm:text-[15px] font-bold text-slate-800 group-hover:text-brand leading-snug">
              THI CÔNG DỰ ÁN RAON ĐÀ NẴNG BEACH HOTEL
            </h3>
            <p class="text-xs text-slate-500 mt-2">
              <i class="fa-solid fa-location-dot text-brand mr-1"></i>Đà Nẵng — Hạng mục: Cửa nhôm Xingfa ven biển chống ăn mòn
            </p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 6: FORM YÊU CẦU & ĐĂNG KÝ NHẬN BÁO GIÁ (NGAY TRANG CHỦ)        -->
  <!-- ====================================================================== -->
  <section id="bao-gia" class="py-10 sm:py-12 bg-brand text-white w-full">
    <div class="kh-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8 items-center">
        <!-- Cột trái: Quyền lợi khách hàng -->
        <div class="lg:col-span-5 space-y-4">
          <h2 class="text-xl sm:text-2xl font-extrabold uppercase leading-snug">
            Đăng ký nhận báo giá &amp; tư vấn miễn phí
          </h2>
          <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
            Để lại thông tin công trình của quý khách, đội ngũ kỹ thuật của <strong>CÔNG TY TNHH KHÁNH HẢI WINDOW</strong> sẽ liên hệ tư vấn mẫu mã, khảo sát đo đạc thực tế và gửi bảng báo giá chi tiết trong vòng 15 phút.
          </p>
          <ul class="space-y-2.5 text-xs sm:text-sm text-blue-50 list-none p-0 m-0">
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-circle-check text-amber-400 shrink-0"></i>
              <span>Khảo sát, đo đạc và lên bản vẽ tận nơi miễn phí tại Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-circle-check text-amber-400 shrink-0"></i>
              <span>Cam kết 100% nhôm Xingfa chính hãng &amp; phụ kiện đồng bộ</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-circle-check text-amber-400 shrink-0"></i>
              <span>Báo giá trực tiếp tại xưởng — Không qua trung gian</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-circle-check text-amber-400 shrink-0"></i>
              <span>Bảo hành chính hãng dài hạn, hỗ trợ bảo trì nhanh 24/7</span>
            </li>
          </ul>
        </div>

        <!-- Cột phải: Form gửi yêu cầu -->
        <div class="lg:col-span-7">
          <form id="quote-form" class="bg-white text-slate-800 rounded-xl p-5 sm:p-6 shadow-xl">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand">
              </div>
              <div>
                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                <input id="q-phone" type="tel" required placeholder="VD: 0917.087.087" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand">
              </div>
              <div>
                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Hạng mục cần báo giá</label>
                <select id="q-service" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm bg-white focus:outline-none focus:border-brand">
                  <option value="Cửa nhôm Xingfa">Cửa nhôm Xingfa (1 - 5 cánh, xếp trượt)</option>
                  <option value="Cửa kính cường lực">Cửa kính cường lực</option>
                  <option value="Cửa nhựa lõi thép">Cửa nhựa lõi thép</option>
                  <option value="Cửa kính tự động">Cửa kính tự động</option>
                  <option value="Cầu thang kính">Cầu thang kính</option>
                  <option value="Kính ốp bếp">Kính ốp bếp</option>
                  <option value="Phòng tắm kính">Phòng tắm kính</option>
                </select>
              </div>
              <div>
                <label for="q-address" class="block text-xs font-semibold text-slate-700 mb-1">Địa chỉ công trình</label>
                <input id="q-address" type="text" placeholder="Quận/Huyện tại Đà Nẵng..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand">
              </div>
              <div class="sm:col-span-2">
                <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú kích thước / Yêu cầu thêm</label>
                <textarea id="q-note" rows="3" placeholder="Nhập sơ bộ số lượng bộ cửa hoặc yêu cầu tư vấn..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-brand"></textarea>
              </div>
            </div>

            <div class="mt-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <button type="submit" class="w-full sm:w-auto bg-accent hover:bg-accent-dark text-white font-bold text-sm px-6 py-3 rounded-lg shadow transition flex items-center justify-center gap-2">
                <i class="fa-solid fa-paper-plane"></i>
                <span>Gửi yêu cầu báo giá</span>
              </button>
              <span class="text-xs text-slate-500 text-center sm:text-right">Hoặc gọi trực tiếp: <strong class="text-brand">0917.087.087</strong></span>
            </div>

            <!-- Thông báo gửi thành công -->
            <div id="quote-feedback" class="hidden mt-4 p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 7: DANH MỤC CÁC BÀI VIẾT / TIN TỨC NỔI BẬT (TRANG CHỦ)         -->
  <!-- ====================================================================== -->
  <section id="tin-tuc" class="py-8 sm:py-12 bg-white w-full">
    <div class="kh-container">
      <div class="flatsome-title">
        <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase text-center">
          Tin tức &amp; kinh nghiệm chọn cửa
        </h2>
      </div>

      <!-- Danh mục bài viết -->
      <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
        <button type="button" onclick="filterArticles('all')" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-brand bg-brand text-white transition">Tất cả bài viết</button>
        <button type="button" onclick="filterArticles('tu-van')" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">Tư vấn cửa nhôm</button>
        <button type="button" onclick="filterArticles('bao-gia')" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">Bảng giá &amp; Kỹ thuật</button>
        <button type="button" onclick="filterArticles('phong-thuy')" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition">Kinh nghiệm thi công</button>
      </div>

      <div id="articles-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
        <!-- Bài viết render từ JS -->
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 8: ĐỐI TÁC CỦA CHÚNG TÔI (6 ẢNH ĐỐI TÁC CHÍNH THỨC)            -->
  <!-- ====================================================================== -->
  <section class="py-8 sm:py-10 bg-slate-50 border-y border-slate-200/70 w-full">
    <div class="kh-container">
      <div class="flatsome-title">
        <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase text-center">
          Đối tác của chúng tôi
        </h2>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 sm:gap-4 items-center">
        <div class="bg-white rounded-xl border border-slate-200 p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-md transition">
          <img src="https://lh3.googleusercontent.com/d/13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk=w400" alt="Đối tác Khánh Hải Window 1" class="max-h-full max-w-full object-contain" onerror="handleImgError(this, '13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk', 'Đối tác 1')">
        </div>
        <div class="bg-white rounded-xl border border-slate-200 p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-md transition">
          <img src="https://lh3.googleusercontent.com/d/1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq=w400" alt="Đối tác Khánh Hải Window 2" class="max-h-full max-w-full object-contain" onerror="handleImgError(this, '1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq', 'Đối tác 2')">
        </div>
        <div class="bg-white rounded-xl border border-slate-200 p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-md transition">
          <img src="https://lh3.googleusercontent.com/d/1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn=w400" alt="Đối tác Khánh Hải Window 3" class="max-h-full max-w-full object-contain" onerror="handleImgError(this, '1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn', 'Đối tác 3')">
        </div>
        <div class="bg-white rounded-xl border border-slate-200 p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-md transition">
          <img src="https://lh3.googleusercontent.com/d/1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT=w400" alt="Đối tác Khánh Hải Window 4" class="max-h-full max-w-full object-contain" onerror="handleImgError(this, '1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT', 'Đối tác 4')">
        </div>
        <div class="bg-white rounded-xl border border-slate-200 p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-md transition">
          <img src="https://lh3.googleusercontent.com/d/1SDcarhnX0yypmqdbawICjYBRtFnKngn-=w400" alt="Đối tác Khánh Hải Window 5" class="max-h-full max-w-full object-contain" onerror="handleImgError(this, '1SDcarhnX0yypmqdbawICjYBRtFnKngn-', 'Đối tác 5')">
        </div>
        <div class="bg-white rounded-xl border border-slate-200 p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-md transition">
          <img src="https://lh3.googleusercontent.com/d/1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg=w400" alt="Đối tác Khánh Hải Window 6" class="max-h-full max-w-full object-contain" onerror="handleImgError(this, '1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg', 'Đối tác 6')">
        </div>
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- SECTION 9: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGAY TRANG CHỦ         -->
  <!-- ====================================================================== -->
  <section id="lien-he" class="py-8 sm:py-12 bg-white w-full">
    <div class="kh-container">
      <div class="flatsome-title">
        <h2 class="text-base sm:text-xl font-extrabold text-brand uppercase text-center">
          Bản đồ chỉ đường &amp; Fanpage chính thức
        </h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
        <!-- Google Map: 149 Lê Đình Kỵ, Cẩm Lệ, Tp.Đà Nẵng -->
        <div class="lg:col-span-7 flex flex-col bg-slate-50 rounded-xl border border-slate-200 overflow-hidden shadow-sm">
          <div class="px-4 py-3 bg-white border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-brand">
              <i class="fa-solid fa-map-location-dot text-accent text-base"></i>
              <span>149 Lê Đình Kỵ, Cẩm Lệ, Tp.Đà Nẵng</span>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&query=149+Lê+Đình+Kỵ,+Cẩm+Lệ,+Đà+Nẵng"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold text-brand hover:underline"
            >
              Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
            </a>
          </div>
          <div class="w-full h-[300px] sm:h-[340px] flex-1 bg-slate-200">
            <iframe
              title="Bản đồ CÔNG TY TNHH KHÁNH HẢI WINDOW - 149 Lê Đình Kỵ, Cẩm Lệ, Tp.Đà Nẵng"
              src="https://maps.google.com/maps?q=149%20L%C3%AA%20%C4%90%C3%ACnh%20K%E1%BB%B5%2C%20C%E1%BA%A9m%20L%E1%BB%87%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Fanpage Facebook hiển thị ngay trang chủ -->
        <div class="lg:col-span-5 flex flex-col bg-slate-50 rounded-xl border border-slate-200 overflow-hidden shadow-sm">
          <div class="px-4 py-3 bg-[#1877f2] text-white flex items-center justify-between">
            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold">
              <i class="fa-brands fa-facebook text-lg"></i>
              <span>Fanpage Facebook Khánh Hải Window</span>
            </div>
            <span class="text-[11px] bg-white/20 px-2 py-0.5 rounded">Chính thức</span>
          </div>

          <!-- Giao diện Fanpage trực quan + luôn hiển thị đẹp trên mọi trình duyệt -->
          <div class="p-4 flex-1 flex flex-col justify-between bg-white">
            <div>
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-28 sm:h-32 rounded-lg overflow-hidden bg-brand-dark">
                <img
                  src="https://lh3.googleusercontent.com/d/1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX=w800"
                  alt="Ảnh bìa Fanpage Khánh Hải Window"
                  class="w-full h-full object-cover opacity-80"
                  onerror="handleImgError(this, '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX', 'Khánh Hải Window Fanpage')"
                >
                <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent"></div>
                <div class="absolute bottom-2.5 left-3 right-3 flex items-end gap-3">
                  <div class="w-12 h-12 rounded-lg bg-white p-1 shadow border border-slate-200 shrink-0 flex items-center justify-center">
                    <img
                      src="https://lh3.googleusercontent.com/d/1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo=w256"
                      alt="Avatar Fanpage Khánh Hải Window"
                      class="w-full h-full object-contain"
                      onerror="handleImgError(this, '1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo', 'KH')"
                    >
                  </div>
                  <div class="min-w-0 text-white">
                    <div class="font-bold text-sm truncate">CÔNG TY TNHH KHÁNH HẢI WINDOW</div>
                    <div class="text-[11px] text-slate-200">Cửa Nhôm Xingfa &amp; Kính Cường Lực Đà Nẵng</div>
                  </div>
                </div>
              </div>

              <!-- Thông tin hoạt động Fanpage -->
              <div class="mt-3 space-y-2 text-xs text-slate-600">
                <p class="leading-relaxed">
                  Theo dõi Fanpage <strong>Khánh Hải Window</strong> để cập nhật hình ảnh thi công thực tế mới nhất tại Đà Nẵng, chương trình ưu đãi lắp đặt và tư vấn trực tuyến qua Messenger.
                </p>
                <div class="flex flex-wrap gap-3 pt-1 text-[11px] text-slate-500 font-medium">
                  <span><i class="fa-solid fa-thumbs-up text-[#1877f2] mr-1"></i>5.2K lượt thích</span>
                  <span><i class="fa-solid fa-star text-amber-500 mr-1"></i>5.0/5 đánh giá</span>
                  <span><i class="fa-solid fa-phone text-brand mr-1"></i>0917.087.087</span>
                </div>
              </div>
            </div>

            <!-- Nút tương tác Fanpage -->
            <div class="mt-4 pt-3 border-t border-slate-100 grid grid-cols-2 gap-2.5">
              <a
                href="https://www.facebook.com/search/top?q=Khánh%20Hải%20Window%20Đà%20Nẵng"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 bg-[#1877f2] hover:bg-[#1465d1] text-white font-semibold text-xs py-2.5 px-3 rounded-lg transition"
              >
                <i class="fa-brands fa-facebook"></i>
                <span>Theo dõi trang</span>
              </a>
              <a
                href="https://zalo.me/0917087087"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 bg-brand-soft hover:bg-brand text-brand hover:text-white font-semibold text-xs py-2.5 px-3 rounded-lg transition"
              >
                <i class="fa-brands fa-facebook-messenger"></i>
                <span>Nhắn tin tư vấn</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ====================================================================== -->
  <!-- FOOTER CHUẨN FLATSOME (4 CỘT GỌN GÀNG, CHUYÊN NGHIỆP)                  -->
  <!-- ====================================================================== -->
  <footer class="bg-[#072a52] text-slate-200 pt-10 pb-6 w-full">
    <div class="kh-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/15">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="inline-block bg-white rounded-lg p-2">
            <img
              src="https://lh3.googleusercontent.com/d/1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo=w400"
              alt="Logo CÔNG TY TNHH KHÁNH HẢI WINDOW"
              class="h-10 w-auto object-contain"
              onerror="handleImgError(this, '1V8IdvEZyTPGObjRUCoO9OK1WRnBqLTwo', 'KHÁNH HẢI WINDOW')"
            >
          </div>
          <h3 class="text-sm font-bold text-white uppercase">CÔNG TY TNHH KHÁNH HẢI WINDOW</h3>
          <ul class="space-y-2 text-xs text-slate-300 list-none p-0 m-0">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-amber-400 mt-0.5 shrink-0"></i>
              <span>149 Lê Đình Kỵ, Cẩm Lệ, Tp.Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-amber-400 shrink-0"></i>
              <a href="tel:0917087087" class="hover:text-white font-semibold">Hotline: 0917.087.087</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-amber-400 shrink-0"></i>
              <span>Website: khanhhaiwindow.com</span>
            </li>
          </ul>
        </div>

        <!-- Cột 2: Cửa nhôm Xingfa -->
        <div>
          <h3 class="text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Cửa nhôm Xingfa</h3>
          <ul class="space-y-2 text-xs text-slate-300 list-none p-0 m-0">
            <li><a href="#san-pham" onclick="filterProductsByKeyword('1 cánh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 1 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('2 cánh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 2 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('3 cánh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 3 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('4 cánh')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 4 cánh</a></li>
            <li><a href="#san-pham" onclick="filterProductsByKeyword('xếp trượt')" class="hover:text-amber-300 transition">Cửa nhôm xingfa 5 cánh</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục sản phẩm -->
        <div>
          <h3 class="text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Danh mục sản phẩm</h3>
          <ul class="space-y-2 text-xs text-slate-300 list-none p-0 m-0">
            <li><a href="#san-pham" onclick="filterProductsByCategory('cua-nhom-xingfa')" class="hover:text-amber-300 transition">Cửa nhôm xingfa</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('cua-nhua-loi-thep')" class="hover:text-amber-300 transition">Cửa nhựa lõi thép</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('cua-kinh-tu-dong')" class="hover:text-amber-300 transition">Cửa kính tự động</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('cau-thang-kinh')" class="hover:text-amber-300 transition">Cầu thang kính</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('kinh-op-bep')" class="hover:text-amber-300 transition">Kính ốp bếp</a></li>
            <li><a href="#san-pham" onclick="filterProductsByCategory('phong-tam-kinh')" class="hover:text-amber-300 transition">Phòng tắm kính</a></li>
          </ul>
        </div>

        <!-- Cột 4: Liên kết nhanh -->
        <div>
          <h3 class="text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Hỗ trợ khách hàng</h3>
          <ul class="space-y-2 text-xs text-slate-300 list-none p-0 m-0">
            <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">Giới thiệu công ty</a></li>
            <li><a href="#cong-trinh" class="hover:text-amber-300 transition">Dự án đã thi công</a></li>
            <li><a href="#bao-gia" class="hover:text-amber-300 transition">Yêu cầu báo giá nhanh</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; kinh nghiệm</a></li>
            <li><a href="#lien-he" class="hover:text-amber-300 transition">Bản đồ &amp; liên hệ</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <p class="text-center sm:text-left">Copyright 2026 &copy; <strong>CÔNG TY TNHH KHÁNH HẢI WINDOW</strong> — khanhhaiwindow.com</p>
        <p>Thiết kế chuẩn Flatsome UX Builder</p>
      </div>
    </div>
  </footer>

  <!-- ====================================================================== -->
  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (MOBILE & DESKTOP)    -->
  <!-- ====================================================================== -->
  <div class="fixed bottom-4 left-3 sm:bottom-6 sm:left-5 z-40 flex flex-col gap-2.5">
    <!-- Nút Zalo nổi -->
    <a
      href="https://zalo.me/0917087087"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0917.087.087"
      class="group flex items-center gap-2 bg-[#0068ff] hover:bg-[#0054cc] text-white rounded-full shadow-lg p-1.5 pr-3 sm:pr-4 transition"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#0068ff] font-extrabold text-xs flex items-center justify-center shrink-0">
        Zalo
      </span>
      <span class="text-xs font-bold whitespace-nowrap hidden sm:inline">Chat Zalo</span>
    </a>

    <!-- Nút Facebook nổi -->
    <a
      href="https://www.facebook.com/search/top?q=Khánh%20Hải%20Window%20Đà%20Nẵng"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Khánh Hải Window"
      class="group flex items-center gap-2 bg-[#1877f2] hover:bg-[#125ec4] text-white rounded-full shadow-lg p-1.5 pr-3 sm:pr-4 transition"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#1877f2] text-lg flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f"></i>
      </span>
      <span class="text-xs font-bold whitespace-nowrap hidden sm:inline">Facebook</span>
    </a>

    <!-- Nút Hotline nổi -->
    <a
      href="tel:0917087087"
      aria-label="Gọi Hotline 0917.087.087"
      class="group flex items-center gap-2 bg-accent hover:bg-accent-dark text-white rounded-full shadow-xl p-1.5 pr-3.5 sm:pr-4 transition"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-accent text-base flex items-center justify-center shrink-0 animate-ring">
        <i class="fa-solid fa-phone"></i>
      </span>
      <span class="text-xs sm:text-sm font-extrabold whitespace-nowrap">0917.087.087</span>
    </a>
  </div>

  <!-- Nút lên đầu trang -->
  <button
    id="back-to-top"
    type="button"
    onclick="window.scrollTo({ top: 0, behavior: 'smooth' })"
    aria-label="Lên đầu trang"
    class="hidden fixed bottom-5 right-4 z-40 w-10 h-10 rounded-full bg-brand hover:bg-brand-dark text-white shadow-lg flex items-center justify-center transition"
  >
    <i class="fa-solid fa-arrow-up text-sm"></i>
  </button>

  <!-- ====================================================================== -->
  <!-- MODAL GIỎ HÀNG (CART DRAWER)                                           -->
  <!-- ====================================================================== -->
  <div id="cart-modal" class="fixed inset-0 bg-slate-900/60 z-50 hidden flex justify-end">
    <div class="w-full max-w-md bg-white h-full shadow-2xl flex flex-col">
      <div class="p-4 bg-brand text-white flex items-center justify-between">
        <h3 class="font-bold text-sm sm:text-base uppercase flex items-center gap-2">
          <i class="fa-solid fa-cart-shopping"></i>
          <span>Giỏ hàng báo giá</span>
        </h3>
        <button id="close-cart-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3">
        <!-- Render sản phẩm trong giỏ -->
      </div>
      <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex items-center justify-between text-sm font-bold">
          <span>Tạm tính (VNĐ/m²):</span>
          <span id="cart-total-price" class="text-accent text-base">0 ₫</span>
        </div>
        <a
          href="#bao-gia"
          onclick="closeCartModal()"
          class="block w-full text-center bg-brand hover:bg-brand-dark text-white font-bold text-sm py-3 rounded-lg transition"
        >
          Gửi yêu cầu báo giá chi tiết
        </a>
      </div>
    </div>
  </div>

  <!-- ====================================================================== -->
  <!-- MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT                                    -->
  <!-- ====================================================================== -->
  <div id="detail-modal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl">
      <div class="p-4 border-b border-slate-200 flex items-center justify-between sticky top-0 bg-white z-10">
        <h3 id="detail-modal-title" class="font-bold text-sm sm:text-base text-brand pr-4">Chi tiết</h3>
        <button type="button" onclick="closeDetailModal()" aria-label="Đóng" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="detail-modal-body" class="p-5"></div>
    </div>
  </div>

  <!-- Toast Thông báo nhẹ nhàng (Không dùng alert) -->
  <div id="toast-box" class="fixed top-20 right-4 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm px-4 py-3 rounded-lg shadow-xl max-w-xs"></div>

  <!-- ====================================================================== -->
  <!-- JAVASCRIPT XỬ LÝ DỮ LIỆU, SLIDER, LỌC SẢN PHẨM, GIỎ HÀNG & FORM        -->
  <!-- ====================================================================== -->
  <script>
    // 1. Hàm xử lý ảnh Google Drive với 2 lớp dự phòng an toàn
    function handleImgError(imgEl, fileId, fallbackText) {
      try {
        const step = imgEl.getAttribute('data-err-step') || '0';
        if (step === '0' && fileId) {
          imgEl.setAttribute('data-err-step', '1');
          imgEl.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1000';
        } else {
          imgEl.onerror = null;
          const safeText = encodeURIComponent(fallbackText || 'KHÁNH HẢI WINDOW');
          imgEl.src = 'https://placehold.co/600x450/0b4a8b/ffffff?text=' + safeText;
        }
      } catch (e) {
        imgEl.onerror = null;
      }
    }

    // 2. Dữ liệu sản phẩm thực tế (6 mẫu Xingfa chính + các mẫu danh mục web mẫu)
    const productsData = [
      {
        id: 'sp-1',
        name: 'Cửa đi quay mở 1 cánh nhôm xingfa',
        category: 'cua-nhom-xingfa',
        categoryLabel: 'Cửa nhôm Xingfa',
        fileId: '1-0eBWGjPwzQ-C9c1Wjws9wt0gbsulkPm',
        oldPrice: 2450000,
        price: 2100000,
        discount: 14,
        spec: 'Nhôm Xingfa hệ 55 dày 2.0mm nhập khẩu Quảng Đông, kính cường lực 8mm, phụ kiện Kinlong chính hãng.'
      },
      {
        id: 'sp-2',
        name: 'Cửa đi quay mở 2 cánh nhôm xingfa',
        category: 'cua-nhom-xingfa',
        categoryLabel: 'Cửa nhôm Xingfa',
        fileId: '1h2r2rbPrEL7dgLE-MiE5lBBuE8gFNehb',
        oldPrice: 2500000,
        price: 2100000,
        discount: 16,
        spec: 'Thiết kế mở quay 2 cánh rộng thoáng, gioăng kép EPDM kín khít tuyệt đối, cách âm cách nhiệt vượt trội.'
      },
      {
        id: 'sp-3',
        name: 'Cửa đi quay mở 3 cánh nhôm xingfa',
        category: 'cua-nhom-xingfa',
        categoryLabel: 'Cửa nhôm Xingfa',
        fileId: '17Qi2D8ntACnVrTeRPZ2V7rC0FmI8ecaR',
        oldPrice: 2480000,
        price: 2100000,
        discount: 15,
        spec: 'Phù hợp mặt tiền nhà phố và biệt thự, sơn tĩnh điện ngoài trời chống phai màu khí hậu biển Đà Nẵng.'
      },
      {
        id: 'sp-4',
        name: 'Cửa đi quay mở 4 cánh nhôm xingfa',
        category: 'cua-nhom-xingfa',
        categoryLabel: 'Cửa nhôm Xingfa',
        fileId: '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-',
        oldPrice: 2550000,
        price: 2100000,
        discount: 18,
        spec: 'Cửa đi chính 4 cánh sang trọng, độ bền kết cấu cao, khóa đa điểm an toàn chống cạy phá.'
      },
      {
        id: 'sp-5',
        name: 'Cửa Nhôm Xingfa Cửa Đi Xếp Trượt',
        category: 'cua-nhom-xingfa',
        categoryLabel: 'Cửa nhôm Xingfa',
        fileId: '1lJpUJBpR_cJp8mIaZ4FnRTynQ_-paNwZ',
        oldPrice: 2600000,
        price: 2150000,
        discount: 17,
        spec: 'Hệ nhôm Xingfa 63 xếp trượt 4-5-6 cánh linh hoạt, mở rộng tối đa không gian kết nối sân vườn, hồ bơi.'
      },
      {
        id: 'sp-6',
        name: 'Cửa sổ mở hất 2 cánh nhôm Xingfa',
        category: 'cua-nhom-xingfa',
        categoryLabel: 'Cửa nhôm Xingfa',
        fileId: '11fS_oEeJtnDICQZ77fJlYl6GhHf-GOhA',
        oldPrice: 2350000,
        price: 1980000,
        discount: 16,
        spec: 'Nhôm Xingfa hệ 55 dày 1.4mm, bản lề chữ A chịu lực chống gió giật, chống hắt nước mưa hiệu quả.'
      },
      {
        id: 'sp-7',
        name: 'Cửa nhựa lõi thép uPVC cao cấp',
        category: 'cua-nhua-loi-thep',
        categoryLabel: 'Cửa nhựa lõi thép',
        fileId: '1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA',
        oldPrice: 1850000,
        price: 1550000,
        discount: 16,
        spec: 'Thanh nhựa Sparlee lõi thép gia cường 1.2mm - 1.5mm, cách âm tốt, thích hợp phòng ngủ và văn phòng.'
      },
      {
        id: 'sp-8',
        name: 'Cửa kính cường lực tự động mắt thần',
        category: 'cua-kinh-tu-dong',
        categoryLabel: 'Cửa kính tự động',
        fileId: '1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ',
        oldPrice: 19500000,
        price: 16800000,
        discount: 14,
        spec: 'Bộ motor tự động cảm biến nhạy bén, kính cường lực 10mm-12mm, lý tưởng cho khách sạn, showroom, siêu thị.'
      },
      {
        id: 'sp-9',
        name: 'Cầu thang kính cường lực tay vịn gỗ',
        category: 'cau-thang-kinh',
        categoryLabel: 'Cầu thang kính',
        fileId: '1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul',
        oldPrice: 1650000,
        price: 1380000,
        discount: 16,
        spec: 'Kính cường lực 10mm-12mm trong suốt, trụ inox 304 chống gỉ kết hợp tay vịn gỗ sang trọng, hiện đại.'
      },
      {
        id: 'sp-10',
        name: 'Kính cường lực ốp bếp sơn màu cao cấp',
        category: 'kinh-op-bep',
        categoryLabel: 'Kính ốp bếp',
        fileId: '1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb',
        oldPrice: 950000,
        price: 780000,
        discount: 18,
        spec: 'Kính cường lực 8mm chịu nhiệt cao, bề mặt nhẵn bóng chống bám dầu mỡ, bảng màu phong thủy đa dạng.'
      },
      {
        id: 'sp-11',
        name: 'Phòng tắm kính cường lực vách mở quay',
        category: 'phong-tam-kinh',
        categoryLabel: 'Phòng tắm kính',
        fileId: '1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH',
        oldPrice: 1750000,
        price: 1450000,
        discount: 17,
        spec: 'Vách kính cường lực 10mm ngăn nước tuyệt đối, phụ kiện VVP / Hafele inox 304 bền bỉ trong môi trường ẩm.'
      }
    ];

    // 3. Dữ liệu bài viết trang chủ (Dựa theo các chủ đề hữu ích của web mẫu)
    const articlesData = [
      {
        id: 'bv-1',
        cat: 'tu-van',
        catName: 'Tư vấn cửa nhôm',
        date: '20/11/2026',
        fileId: '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX',
        title: 'Cửa nhôm Xingfa có phù hợp với khí hậu ven biển Đà Nẵng không?',
        excerpt: 'Phân tích khả năng chống ăn mòn muối biển, chịu gió bão và độ kín nước của hệ nhôm Xingfa nhập khẩu chính hãng.',
        content: 'Đà Nẵng là thành phố biển có độ ẩm cao và thường xuyên chịu ảnh hưởng của gió bão. Cửa nhôm Xingfa nhập khẩu tem đỏ với lớp sơn tĩnh điện công nghệ cao và hệ gioăng kép EPDM giúp ngăn nước mưa tuyệt đối, không bị cong vênh mối mọt như cửa gỗ và giữ bền màu trên 20 năm.'
      },
      {
        id: 'bv-2',
        cat: 'bao-gia',
        catName: 'Bảng giá & Kỹ thuật',
        date: '15/11/2026',
        fileId: '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-',
        title: 'Cách nhận biết nhôm Xingfa tem đỏ Quảng Đông & phụ kiện Kinlong chuẩn',
        excerpt: 'Hướng dẫn kiểm tra mã QR, độ dày thanh nhôm 1.4mm - 2.0mm, ánh kim mặt cắt và phụ kiện đồng bộ tránh hàng giả.',
        content: 'Để đảm bảo chất lượng công trình, khách hàng nên kiểm tra tem đỏ sắc nét có mã QR truy xuất nguồn gốc, bề mặt thanh nhôm có lớp mạ crom ánh kim bên trong khoang rỗng, độ dày đúng chuẩn hệ 55 (1.4mm cho cửa sổ, 2.0mm cho cửa đi) và keo silicone trung tính chống thấm.'
      },
      {
        id: 'bv-3',
        cat: 'tu-van',
        catName: 'Tư vấn cửa nhôm',
        date: '10/11/2026',
        fileId: '1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA',
        title: 'So sánh cửa nhôm Xingfa và cửa nhựa lõi thép: Nên chọn loại nào?',
        excerpt: 'Đánh giá chi tiết ưu nhược điểm về độ bền, thẩm mỹ, khả năng cách âm và chi phí đầu tư cho từng vị trí lắp đặt.',
        content: 'Cửa nhôm Xingfa nổi bật về độ cứng cáp, chịu lực gió mạnh, thẩm mỹ hiện đại nên rất phù hợp cho cửa mặt tiền, ban công, cửa xếp trượt. Trong khi đó, cửa nhựa lõi thép có giá thành mềm hơn và cách âm tốt, thích hợp làm cửa thông phòng hoặc văn phòng trong nhà.'
      },
      {
        id: 'bv-4',
        cat: 'phong-thuy',
        catName: 'Kinh nghiệm thi công',
        date: '05/11/2026',
        fileId: '1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH',
        title: 'Kinh nghiệm lắp đặt phòng tắm kính và cầu thang kính an toàn, bền đẹp',
        excerpt: 'Lưu ý quan trọng khi chọn độ dày kính cường lực, phụ kiện inox 304 và kỹ thuật bơm keo chống rò nước.',
        content: 'Khi thi công phòng tắm kính và cầu thang kính tại Đà Nẵng, Khánh Hải Window luôn sử dụng kính cường lực phôi chuẩn độ dày 10mm - 12mm kết hợp kẹp kính, bản lề inox 304 chống rỉ sét để đảm bảo an toàn tuyệt đối và vận hành êm ái nhiều năm liền.'
      }
    ];

    let currentCategory = 'all';
    let currentKeyword = '';
    let cart = [];

    function formatVND(num) {
      return Number(num).toLocaleString('vi-VN') + ' ₫';
    }

    // 4. Render lưới sản phẩm (Đảm bảo 2 cột trên mobile, tên đầy đủ không tràn, giá & giảm % góc trên trái)
    function renderProducts() {
      const grid = document.getElementById('products-grid');
      const statusBar = document.getElementById('search-status-bar');
      const statusText = document.getElementById('search-status-text');

      let filtered = productsData.filter(function(item) {
        const matchCat = currentCategory === 'all' || item.category === currentCategory;
        const kw = currentKeyword.trim().toLowerCase();
        const matchKw = !kw || item.name.toLowerCase().includes(kw) || item.categoryLabel.toLowerCase().includes(kw) || item.spec.toLowerCase().includes(kw);
        return matchCat && matchKw;
      });

      if (currentKeyword.trim() !== '' || currentCategory !== 'all') {
        statusBar.classList.remove('hidden');
        statusText.textContent = 'Đang hiển thị ' + filtered.length + ' sản phẩm phù hợp' + (currentKeyword ? ' cho từ khóa "' + currentKeyword + '"' : '') + '.';
      } else {
        statusBar.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = '<div class="col-span-2 md:col-span-3 lg:col-span-4 text-center py-10 bg-slate-50 rounded-xl border border-slate-200 text-slate-600 text-sm">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác hoặc bấm "Xem tất cả".</div>';
        return;
      }

      grid.innerHTML = filtered.map(function(sp) {
        return `
          <div class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md hover:border-brand/40 transition flex flex-col">
            <div class="relative aspect-square w-full overflow-hidden bg-slate-100">
              <!-- Giảm giá % góc trên bên trái sản phẩm -->
              <span class="absolute top-2 left-2 z-10 bg-accent text-white text-[11px] sm:text-xs font-extrabold px-2 py-0.5 rounded-md shadow-sm">
                -${sp.discount}%
              </span>
              <img
                src="https://lh3.googleusercontent.com/d/${sp.fileId}=w600"
                alt="${sp.name}"
                class="w-full h-full object-cover group-hover:scale-105 transition duration-300 cursor-pointer"
                onclick="openProductModal('${sp.id}')"
                onerror="handleImgError(this, '${sp.fileId}', '${sp.name}')"
              >
            </div>

            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
              <div>
                <p class="text-[10px] sm:text-[11px] font-medium text-slate-400 uppercase mb-1">${sp.categoryLabel}</p>
                <!-- Tên sản phẩm đầy đủ, không cắt chữ, không tràn khung -->
                <h3
                  onclick="openProductModal('${sp.id}')"
                  class="text-[12px] sm:text-[14px] font-bold text-slate-800 group-hover:text-brand leading-snug break-words whitespace-normal cursor-pointer"
                >
                  ${sp.name}
                </h3>
              </div>

              <div class="space-y-2 pt-1">
                <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                  <span class="text-[13px] sm:text-[15px] font-extrabold text-accent">${formatVND(sp.price)}</span>
                  <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(sp.oldPrice)}</span>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5">
                  <button
                    type="button"
                    onclick="addToCart('${sp.id}')"
                    class="w-full bg-brand hover:bg-brand-dark text-white font-semibold text-[11px] sm:text-xs py-2 px-2 rounded-lg transition flex items-center justify-center gap-1"
                  >
                    <i class="fa-solid fa-cart-plus text-[11px]"></i>
                    <span>Mua hàng</span>
                  </button>
                  <button
                    type="button"
                    onclick="openProductModal('${sp.id}')"
                    class="w-full bg-slate-100 hover:bg-brand-soft text-slate-700 hover:text-brand font-semibold text-[11px] sm:text-xs py-2 px-2 rounded-lg transition"
                  >
                    Xem nhanh
                  </button>
                </div>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function updateFilterTabStyles(activeCat) {
      document.querySelectorAll('.filter-tab').forEach(function(btn) {
        if (btn.getAttribute('data-cat') === activeCat) {
          btn.className = 'filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-brand bg-brand text-white transition';
        } else {
          btn.className = 'filter-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition';
        }
      });
    }

    function filterProductsByCategory(cat) {
      currentCategory = cat;
      currentKeyword = '';
      document.getElementById('header-search-input').value = '';
      updateFilterTabStyles(cat);
      renderProducts();
    }

    function filterProductsByKeyword(kw) {
      currentCategory = 'all';
      currentKeyword = kw;
      updateFilterTabStyles('all');
      renderProducts();
    }

    function resetProductFilters() {
      currentCategory = 'all';
      currentKeyword = '';
      document.getElementById('header-search-input').value = '';
      document.getElementById('header-category-select').value = 'all';
      updateFilterTabStyles('all');
      renderProducts();
    }

    // 5. Render danh mục bài viết trang chủ
    function renderArticles(catFilter) {
      const grid = document.getElementById('articles-grid');
      const list = catFilter === 'all' ? articlesData : articlesData.filter(function(a) { return a.cat === catFilter; });

      grid.innerHTML = list.map(function(bv) {
        return `
          <article class="group bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openArticleModal('${bv.id}')">
              <img
                src="https://lh3.googleusercontent.com/d/${bv.fileId}=w600"
                alt="${bv.title}"
                class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                onerror="handleImgError(this, '${bv.fileId}', 'Tin tức Khánh Hải')"
              >
            </div>
            <div class="p-4 flex-1 flex flex-col justify-between gap-2">
              <div>
                <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1.5">
                  <span class="font-semibold text-brand">${bv.catName}</span>
                  <span>${bv.date}</span>
                </div>
                <h3 onclick="openArticleModal('${bv.id}')" class="text-sm font-bold text-slate-800 group-hover:text-brand leading-snug cursor-pointer">
                  ${bv.title}
                </h3>
                <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                  ${bv.excerpt}
                </p>
              </div>
              <button type="button" onclick="openArticleModal('${bv.id}')" class="text-left text-xs font-bold text-brand hover:underline pt-1">
                Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px] ml-0.5"></i>
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    function filterArticles(cat) {
      document.querySelectorAll('.article-tab').forEach(function(btn) {
        const isMatch = btn.getAttribute('onclick').includes("'" + cat + "'");
        btn.className = isMatch
          ? 'article-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-brand bg-brand text-white transition'
          : 'article-tab px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 bg-slate-50 text-slate-700 hover:border-brand hover:text-brand transition';
      });
      renderArticles(cat);
    }

    // 6. Modal xem nhanh sản phẩm & đọc bài viết
    function openProductModal(id) {
      const sp = productsData.find(function(item) { return item.id === id; });
      if (!sp) return;
      document.getElementById('detail-modal-title').textContent = sp.name;
      document.getElementById('detail-modal-body').innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-xl overflow-hidden border border-slate-200 bg-slate-50">
            <span class="absolute top-2.5 left-2.5 bg-accent text-white text-xs font-extrabold px-2.5 py-1 rounded-md">-${sp.discount}%</span>
            <img src="https://lh3.googleusercontent.com/d/${sp.fileId}=w800" alt="${sp.name}" class="w-full aspect-square object-cover" onerror="handleImgError(this, '${sp.fileId}', '${sp.name}')">
          </div>
          <div class="space-y-3">
            <p class="text-xs font-semibold text-brand uppercase">${sp.categoryLabel}</p>
            <div class="flex items-baseline gap-2.5">
              <span class="text-xl font-extrabold text-accent">${formatVND(sp.price)}</span>
              <span class="text-sm text-slate-400 line-through">${formatVND(sp.oldPrice)}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${sp.spec}</p>
            <ul class="text-xs text-slate-600 space-y-1.5 list-none p-0 pt-1">
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Miễn phí khảo sát đo đạc tại Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Bảo hành chính hãng dài hạn</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hotline tư vấn: <strong>0917.087.087</strong></li>
            </ul>
            <div class="pt-3 flex flex-col gap-2">
              <button type="button" onclick="addToCart('${sp.id}'); closeDetailModal();" class="w-full bg-brand hover:bg-brand-dark text-white font-bold text-sm py-2.5 rounded-lg transition">
                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ báo giá
              </button>
              <a href="tel:0917087087" class="w-full text-center bg-accent hover:bg-accent-dark text-white font-bold text-sm py-2.5 rounded-lg transition">
                <i class="fa-solid fa-phone mr-1.5"></i>Gọi ngay 0917.087.087
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openArticleModal(id) {
      const bv = articlesData.find(function(item) { return item.id === id; });
      if (!bv) return;
      document.getElementById('detail-modal-title').textContent = bv.title;
      document.getElementById('detail-modal-body').innerHTML = `
        <div class="space-y-4">
          <img src="https://lh3.googleusercontent.com/d/${bv.fileId}=w800" alt="${bv.title}" class="w-full max-h-72 object-cover rounded-xl" onerror="handleImgError(this, '${bv.fileId}', '${bv.title}')">
          <div class="text-xs text-slate-500 flex items-center gap-3">
            <span class="font-semibold text-brand">${bv.catName}</span>
            <span>|</span>
            <span>Ngày đăng: ${bv.date}</span>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">${bv.content}</p>
          <div class="p-4 rounded-lg bg-brand-soft text-xs sm:text-sm text-brand">
            Quý khách cần tư vấn chi tiết hơn xin liên hệ <strong>CÔNG TY TNHH KHÁNH HẢI WINDOW</strong> — Địa chỉ: 149 Lê Đình Kỵ, Cẩm Lệ, Tp.Đà Nẵng — Hotline: <strong>0917.087.087</strong>.
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // 7. Giỏ hàng (Cart)
    function addToCart(id) {
      const sp = productsData.find(function(item) { return item.id === id; });
      if (!sp) return;
      const existing = cart.find(function(c) { return c.id === id; });
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ id: sp.id, name: sp.name, price: sp.price, fileId: sp.fileId, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + sp.name + '" vào giỏ hàng!');
    }

    function changeCartQty(id, delta) {
      const idx = cart.findIndex(function(c) { return c.id === id; });
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalQty = cart.reduce(function(sum, item) { return sum + item.qty; }, 0);
      const totalPrice = cart.reduce(function(sum, item) { return sum + (item.price * item.qty); }, 0);
      document.getElementById('cart-count-badge').textContent = totalQty;
      document.getElementById('cart-total-price').textContent = formatVND(totalPrice);

      const listEl = document.getElementById('cart-items-list');
      if (cart.length === 0) {
        listEl.innerHTML = '<div class="text-center py-12 text-slate-400 text-sm"><i class="fa-solid fa-cart-shopping text-3xl mb-3 opacity-40 block"></i>Chưa có sản phẩm nào trong giỏ hàng.</div>';
        return;
      }

      listEl.innerHTML = cart.map(function(item) {
        return `
          <div class="flex items-center gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
            <img src="https://lh3.googleusercontent.com/d/${item.fileId}=w200" alt="${item.name}" class="w-14 h-14 rounded-md object-cover shrink-0" onerror="handleImgError(this, '${item.fileId}', 'SP')">
            <div class="flex-1 min-w-0">
              <div class="text-xs font-bold text-slate-800 leading-snug">${item.name}</div>
              <div class="text-xs font-extrabold text-accent mt-0.5">${formatVND(item.price)}</div>
              <div class="flex items-center gap-2 mt-1.5">
                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">-</button>
                <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">+</button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function openCartModal() {
      document.getElementById('cart-modal').classList.remove('hidden');
    }

    function closeCartModal() {
      document.getElementById('cart-modal').classList.add('hidden');
    }

    // 8. Banner Slider tự trượt 2 ảnh bằng nhau + hỗ trợ vuốt cảm ứng
    let currentSlide = 0;
    let sliderTimer = null;

    function goToSlide(index) {
      const slides = document.querySelectorAll('.banner-slide');
      const dots = document.querySelectorAll('.banner-dot');
      if (!slides.length) return;
      currentSlide = (index + slides.length) % slides.length;
      slides.forEach(function(s, i) {
        s.classList.toggle('active', i === currentSlide);
      });
      dots.forEach(function(d, i) {
        if (i === currentSlide) {
          d.classList.add('w-6', 'bg-white');
          d.classList.remove('w-2.5', 'bg-white/50');
        } else {
          d.classList.remove('w-6', 'bg-white');
          d.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startSliderAutoPlay() {
      clearInterval(sliderTimer);
      sliderTimer = setInterval(function() {
        goToSlide(currentSlide + 1);
      }, 5000);
    }

    // 9. Mobile Drawer & Toast
    function openMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
    }

    function closeMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.add('hidden');
    }

    function toggleSubmenu(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    let toastTimeout = null;
    function showToast(msg) {
      const toast = document.getElementById('toast-box');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(function() {
        toast.classList.add('hidden');
      }, 2800);
    }

    // 10. Khởi tạo sự kiện sau khi tải trang
    window.addEventListener('DOMContentLoaded', function() {
      renderProducts();
      renderArticles('all');
      updateCartUI();
      startSliderAutoPlay();

      // Sự kiện nút Banner
      document.getElementById('banner-prev').addEventListener('click', function() {
        goToSlide(currentSlide - 1);
        startSliderAutoPlay();
      });
      document.getElementById('banner-next').addEventListener('click', function() {
        goToSlide(currentSlide + 1);
        startSliderAutoPlay();
      });

      // Hỗ trợ vuốt cảm ứng (swipe) cho banner trên điện thoại
      const sliderEl = document.getElementById('hero-slider');
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', function(e) {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', function(e) {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 45) {
          goToSlide(diff > 0 ? currentSlide - 1 : currentSlide + 1);
          startSliderAutoPlay();
        }
      }, { passive: true });

      // Menu Mobile & Giỏ hàng
      document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
      document.getElementById('close-mobile-menu').addEventListener('click', closeMobileMenu);
      document.getElementById('mobile-drawer-overlay').addEventListener('click', function(e) {
        if (e.target === this) closeMobileMenu();
      });

      document.getElementById('open-cart-btn').addEventListener('click', openCartModal);
      document.getElementById('close-cart-btn').addEventListener('click', closeCartModal);
      document.getElementById('cart-modal').addEventListener('click', function(e) {
        if (e.target === this) closeCartModal();
      });

      document.getElementById('detail-modal').addEventListener('click', function(e) {
        if (e.target === this) closeDetailModal();
      });

      // Tìm kiếm trên Header
      document.getElementById('header-search-form').addEventListener('submit', function(e) {
        e.preventDefault();
        const cat = document.getElementById('header-category-select').value;
        const kw = document.getElementById('header-search-input').value;
        currentCategory = cat;
        currentKeyword = kw;
        updateFilterTabStyles(cat);
        renderProducts();
        document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
      });

      // Xử lý Form yêu cầu báo giá
      document.getElementById('quote-form').addEventListener('submit', function(e) {
        e.preventDefault();
        const name = document.getElementById('q-name').value.trim();
        const phone = document.getElementById('q-phone').value.trim();
        const service = document.getElementById('q-service').value;
        const feedback = document.getElementById('quote-feedback');

        feedback.innerHTML = '<i class="fa-solid fa-circle-check mr-1.5"></i>Cảm ơn <strong>' + name + '</strong>! Yêu cầu báo giá hạng mục <strong>' + service + '</strong> (SĐT: ' + phone + ') đã được gửi đến <strong>CÔNG TY TNHH KHÁNH HẢI WINDOW</strong>. Chúng tôi sẽ gọi lại tư vấn trong ít phút!';
        feedback.classList.remove('hidden');
        this.reset();
        showToast('Đã gửi yêu cầu báo giá thành công!');
      });

      // Nút lên đầu trang
      window.addEventListener('scroll', function() {
        const btn = document.getElementById('back-to-top');
        if (window.scrollY > 320) {
          btn.classList.remove('hidden');
        } else {
          btn.classList.add('hidden');
        }
      });
    });
  </script>
</body>
</html>
