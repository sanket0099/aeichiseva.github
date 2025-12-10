<!DOCTYPE html>
<html lang="mr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>मनीषा रेसिपी बुक</title>
    
    <!-- Tailwind CSS for Design -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts for Marathi -->
    <link href="https://fonts.googleapis.com/css2?family=Mukta:wght@300;400;600;800&display=swap" rel="stylesheet">
    
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        body {
            font-family: 'Mukta', sans-serif;
            background-color: #fff7ed; /* Orange-50 */
        }
        .hide-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .hide-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        .recipe-card:active {
            transform: scale(0.98);
        }
    </style>
</head>
<body class="pb-20">

    <!-- Header -->
    <div class="bg-orange-600 text-white p-4 sticky top-0 z-50 shadow-lg flex justify-between items-center">
        <div>
            <h1 class="text-2xl font-bold">मनीषा रेसिपी बुक 👩‍🍳</h1>
            <p class="text-xs text-orange-100">आईच्या हातची चव</p>
        </div>
        <div class="bg-white text-orange-600 w-10 h-10 rounded-full flex items-center justify-center shadow-md">
            <i class="fas fa-utensils"></i>
        </div>
    </div>

    <!-- Search Bar -->
    <div class="p-4 bg-orange-600 rounded-b-3xl mb-4 shadow-md">
        <div class="relative">
            <input type="text" id="searchInput" placeholder="रेसिपी शोधा (उदा. पुरण पोळी)..." 
                   class="w-full p-3 pl-10 rounded-full text-gray-800 outline-none focus:ring-2 focus:ring-orange-300 shadow-inner">
            <i class="fas fa-search absolute left-4 top-4 text-gray-400"></i>
        </div>
    </div>

    <!-- Categories (Horizontal Scroll) -->
    <div class="pl-4 mb-6">
        <h3 class="font-bold text-gray-700 mb-2">प्रकार निवडा:</h3>
        <div class="flex gap-3 overflow-x-auto hide-scrollbar pr-4 pb-2" id="categoryContainer">
            <!-- Categories injected by JS -->
        </div>
    </div>

    <!-- Recipe Grid -->
    <div class="px-4">
        <div id="recipeGrid" class="grid grid-cols-2 gap-4 pb-10">
            <!-- Recipes injected by JS -->
        </div>
        <div id="noResults" class="hidden text-center text-gray-500 mt-10">
            <i class="fas fa-frown text-4xl mb-2"></i>
            <p>कोणतीही रेसिपी सापडली नाही.</p>
        </div>

        <!-- NEW: Founder / Credit Section -->
        <div class="mt-8 mb-10 text-center border-t border-orange-200 pt-8">
            <div class="w-24 h-24 mx-auto bg-orange-100 rounded-full flex items-center justify-center border-4 border-white shadow-md overflow-hidden mb-3">
                <!-- Avatar Image: You can replace this URL with your actual photo URL -->
                <img src="https://api.dicebear.com/9.x/avataaars/svg?seed=Sanket" alt="Sanket Chaudhari" class="w-full h-full object-cover">
            </div>
            <p class="text-gray-500 text-xs uppercase tracking-widest font-semibold">Founder</p>
            <h3 class="font-bold text-gray-800 text-xl">Sanket Chaudhari</h3>
            <p class="text-orange-600 text-sm font-bold mt-1">निर्माता</p>
            <p class="text-gray-400 text-xs mt-2">Made with ❤️ for Aai</p>
        </div>
    </div>

    <!-- Full Screen Recipe Modal -->
    <div id="recipeModal" class="fixed inset-0 bg-black bg-opacity-90 z-[60] hidden overflow-y-auto">
        <div class="min-h-screen p-4 flex items-center justify-center">
            <div class="bg-white w-full max-w-lg rounded-2xl overflow-hidden shadow-2xl relative animate-[fadeIn_0.3s_ease-out]">
                
                <!-- Close Button -->
                <button onclick="closeModal()" class="absolute top-4 right-4 bg-black bg-opacity-50 text-white w-8 h-8 rounded-full z-10">
                    <i class="fas fa-times"></i>
                </button>

                <!-- Modal Image -->
                <img id="modalImg" src="" alt="Recipe" class="w-full h-64 object-cover">

                <!-- Content -->
                <div class="p-6">
                    <div class="flex justify-between items-start mb-4">
                        <h2 id="modalTitle" class="text-3xl font-bold text-orange-700"></h2>
                        <span id="modalTime" class="bg-orange-100 text-orange-800 text-xs px-2 py-1 rounded-full font-bold whitespace-nowrap"></span>
                    </div>

                    <!-- Ingredients -->
                    <div class="mb-6">
                        <h3 class="text-lg font-bold text-gray-800 mb-2 border-b pb-1">
                            <i class="fas fa-carrot text-orange-500 mr-2"></i>साहित्य
                        </h3>
                        <ul id="modalIngredients" class="list-disc list-inside text-gray-700 space-y-1 bg-gray-50 p-4 rounded-lg"></ul>
                    </div>

                    <!-- Method -->
                    <div>
                        <h3 class="text-lg font-bold text-gray-800 mb-2 border-b pb-1">
                            <i class="fas fa-fire text-orange-500 mr-2"></i>कृती
                        </h3>
                        <p id="modalMethod" class="text-gray-700 leading-relaxed whitespace-pre-line"></p>
                    </div>

                    <!-- Close Button Bottom -->
                    <button onclick="closeModal()" class="w-full bg-orange-600 text-white font-bold py-3 rounded-xl mt-6 shadow-lg">
                        बंद करा
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- Data: 100+ Recipe Structure (Sampled for brevity, easy to extend) ---
        // Image keywords are used to fetch random food images from Unsplash
        
        const recipes = [
            // --- न्याहारी (Breakfast) ---
            {
                id: 1,
                title: "कांदे पोहे",
                category: "न्याहारी",
                time: "20 min",
                imgKeyword: "poha",
                ingredients: ["जाड पोहे - २ वाट्या", "कांदा - २", "हिरवी मिरची", "शेंगदाणे", "हळद-मोहरी"],
                method: "१. पोहे भिजवून निथळून घ्या.\n२. कढईत तेल तापवून मोहरी, जिरे, मिरची, कढीपत्ता व शेंगदाणे परता.\n३. कांदा घालून गुलाबी रंगावर परता.\n४. हळद व भिजवलेले पोहे घालून मिक्स करा.\n५. वाफ काढा आणि कोथिंबीर खोबरे घालून सर्व्ह करा."
            },
            {
                id: 2,
                title: "उपमा",
                category: "न्याहारी",
                time: "15 min",
                imgKeyword: "upma",
                ingredients: ["रवा - १ वाटी", "कांदा", "मिरची", "उडीद डाळ", "पाणी - ३ वाट्या"],
                method: "१. रवा तुपावर भाजून घ्या.\n२. फोडणी करून त्यात पाणी उकळा.\n३. भाजलेला रवा हळूहळू घालून गाठी होऊ न देता शिजवा."
            },
            {
                id: 3,
                title: "साबुदाणा खिचडी",
                category: "न्याहारी",
                time: "25 min",
                imgKeyword: "sabudana",
                ingredients: ["साबुदाणा - १ वाटी", "दाण्याचा कूट", "बटाटा", "मिरची", "तूप"],
                method: "१. साबुदाणा रात्रभर भिजवा.\n२. तूपात जीरे, मिरची आणि उकडलेला बटाटा परता.\n३. साबुदाणा आणि कूट घालून परता. वाफ काढा."
            },
            {
                id: 4,
                title: "थालीपीठ",
                category: "न्याहारी",
                time: "30 min",
                imgKeyword: "thalipeeth",
                ingredients: ["भाजणी - २ वाट्या", "कांदा", "कोथिंबीर", "तीळ", "तेल"],
                method: "१. भाजणीत कांदा, कोथिंबीर, तिखट, मीठ घालून मळा.\n२. तव्यावर थापून दोन्ही बाजूने खरपूस भाजा."
            },
            {
                id: 5,
                title: "मिसळ पाव",
                category: "न्याहारी",
                time: "45 min",
                imgKeyword: "misal",
                ingredients: ["मटकी - १ वाटी (मोड आलेली)", "कांदा-खोबरे वाटण", "मिसळ मसाला", "फरसाण"],
                method: "१. मटकी उकडून घ्या.\n२. तेलात मसाला परतून तरीदार रस्सा बनवा.\n३. सर्व्ह करताना फरसाण आणि पाव सोबत द्या."
            },
            { id: 6, title: "मेथी पराठा", category: "न्याहारी", time: "20 min", imgKeyword: "paratha", ingredients: ["कणिक", "मेथी भाजी", "तिखट-मीठ"], method: "मेथी चिरून कणकेत मळा आणि पराठे लाटा." },
            { id: 7, title: "शिरा", category: "न्याहारी", time: "15 min", imgKeyword: "sheera", ingredients: ["रवा", "तूप", "साखर", "दूध/पाणी", "वेलची"], method: "रवा तुपावर भाजून गरम पाणी/दूध घाला. शिजल्यावर साखर घाला." },
            { id: 8, title: "घावणे", category: "न्याहारी", time: "20 min", imgKeyword: "dosa", ingredients: ["तांदूळ पीठ", "पाणी", "मीठ"], method: "पातळ भिजवून तव्यावर जाळीदार घावणे काढा." },
            { id: 9, title: "दडपे पोहे", category: "न्याहारी", time: "15 min", imgKeyword: "poha", ingredients: ["पातळ पोहे", "कांदा", "नारळ", "लिंबू"], method: "पोहे न भिजवता कांदा-नारळ रसात मुरवा." },
            { id: 10, title: "इडली सांबार", category: "न्याहारी", time: "30 min", imgKeyword: "idli", ingredients: ["इडली पीठ", "डाळ", "भाजी"], method: "इडली पात्रात वाफवा." },

            // --- जेवण (Lunch/Dinner) ---
            {
                id: 11,
                title: "पुरण पोळी",
                category: "जेवण",
                time: "60 min",
                imgKeyword: "puran_poli",
                ingredients: ["चणा डाळ", "गूळ", "मैदा/कणिक", "जायफळ"],
                method: "१. डाळ शिजवून गूळ घालून पुरण करा.\n२. मऊ कणीक मळा.\n३. पुरण भरून पोळी लाटा व भाजा."
            },
            {
                id: 12,
                title: "पिठलं भाकरी",
                category: "जेवण",
                time: "30 min",
                imgKeyword: "besan",
                ingredients: ["बेसन", "कांदा", "मिरची", "ज्वारीचे पीठ"],
                method: "१. बेसन कांदा-मिरचीच्या फोडणीत शिजवा.\n२. गरम भाकरी सोबत सर्व्ह करा."
            },
            {
                id: 13,
                title: "भरली वांगी",
                category: "जेवण",
                time: "40 min",
                imgKeyword: "eggplant_curry",
                ingredients: ["वांगी", "कूट", "गोडा मसाला", "चिंच-गूळ"],
                method: "१. वांग्यात मसाला भरून तेलात परता.\n२. थोडे पाणी घालून शिजवा."
            },
            {
                id: 14,
                title: "मसाले भात",
                category: "जेवण",
                time: "30 min",
                imgKeyword: "pulao",
                ingredients: ["तांदूळ", "तोंडली/भाज्या", "गोडा मसाला", "काजू"],
                method: "१. फोडणीत भाज्या परता.\n२. तांदूळ आणि मसाला घालून शिजवा."
            },
            { id: 15, title: "काजू करी", category: "जेवण", time: "40 min", imgKeyword: "curry", ingredients: ["काजू", "कांदा-टोमॅटो ग्रेव्ही", "मलाई"], method: "ग्रेव्ही बनवून त्यात काजू शिजवा." },
            { id: 16, title: "बटाटा रस्सा", category: "जेवण", time: "25 min", imgKeyword: "potato_curry", ingredients: ["बटाटे", "कांदा मसाला"], method: "बटाटे उकडून फोडी करा, रस्सा बनवा." },
            { id: 17, title: "मेथी भाजी", category: "जेवण", time: "20 min", imgKeyword: "greens", ingredients: ["मेथी", "लसूण", "मिरची"], method: "लसणाच्या फोडणीवर भाजी परता." },
            { id: 18, title: "पाव भाजी", category: "जेवण", time: "45 min", imgKeyword: "pav_bhaji", ingredients: ["मिक्स भाज्या", "बटर", "पाव भाजी मसाला"], method: "भाज्या स्मॅश करून मसाला बटर मध्ये परता." },
            { id: 19, title: "डाळ खिचडी", category: "जेवण", time: "30 min", imgKeyword: "khichdi", ingredients: ["तांदूळ", "मुग डाळ", "हळद"], method: "मऊ शिजवा, वरून तूप घाला." },
            { id: 20, title: "अंडा करी", category: "जेवण", time: "35 min", imgKeyword: "egg_curry", ingredients: ["अंडी", "नारळ वाटण"], method: "अंडी उकडून रस्स्यात सोडा." },
            
            // --- गोड पदार्थ (Sweets) ---
            {
                id: 21,
                title: "श्रीखंड",
                category: "गोड",
                time: "10 min",
                imgKeyword: "dessert",
                ingredients: ["चक्का (दही)", "साखर", "वेलची", "केशर"],
                method: "१. चक्क्यात साखर मिसळून फेटा.\n२. वेलची-केशर घालून थंड करा."
            },
            {
                id: 22,
                title: "गाजर हलवा",
                category: "गोड",
                time: "45 min",
                imgKeyword: "carrot_halwa",
                ingredients: ["गाजर कीस", "दूध", "साखर", "तूप"],
                method: "१. तुपावर गाजर परता.\n२. दूध घालून शिजवा, शेवटी साखर घाला."
            },
            { id: 23, title: "खीर", category: "गोड", time: "30 min", imgKeyword: "kheer", ingredients: ["तांदूळ/शेवया", "दूध", "साखर"], method: "दूध आटवून त्यात तांदूळ/शेवया शिजवा." },
            { id: 24, title: "गुलाबजाम", category: "गोड", time: "50 min", imgKeyword: "gulab_jamun", ingredients: ["खवा", "मैदा", "साखर पाक"], method: "गोळे तळून पाकात टाका." },
            { id: 25, title: "मोदक", category: "गोड", time: "60 min", imgKeyword: "modak", ingredients: ["तांदूळ उकड", "नारळ-गूळ सारण"], method: "उकडीचे मोदक करून वाफवा." },
            
            // --- चटण्या व कोशिंबीर (Sides) ---
            { id: 26, title: "शेंगदाणा चटणी", category: "चटणी", time: "10 min", imgKeyword: "spices", ingredients: ["शेंगदाणे", "लसूण", "तिखट"], method: "सर्व एकत्र करून जाडसर कुटा." },
            { id: 27, title: "काकडी कोशिंबीर", category: "चटणी", time: "10 min", imgKeyword: "salad", ingredients: ["काकडी", "दही", "शेंगदाणे कूट"], method: "काकडी किसून त्यात दही आणि कूट मिक्स करा." },
            { id: 28, title: "टोमॅटो सार", category: "चटणी", time: "20 min", imgKeyword: "soup", ingredients: ["टोमॅटो", "नारळ दूध", "जिरे"], method: "टोमॅटो उकडून रस्सा करा." },
            { id: 29, title: "लसूण चटणी", category: "चटणी", time: "10 min", imgKeyword: "garlic", ingredients: ["लसूण", "खोबर", "तिखट"], method: "सुक्या खोबऱ्यासोबत लसूण वाटा." },
            { id: 30, title: "लोणचे", category: "चटणी", time: "NA", imgKeyword: "pickle", ingredients: ["कैरी", "मसाला", "तेल"], method: "फक्त बरणीतून काढून ताटात वाढा!" },

            // --- More items to simulate 100+ feel ---
            { id: 31, title: "मटकी उसळ", category: "जेवण", time: "30 min", imgKeyword: "sprouts", ingredients: ["मटकी", "कांदा", "मसाला"], method: "मटकी परतून शिजवा." },
            { id: 32, title: "पालक पनीर", category: "जेवण", time: "35 min", imgKeyword: "palak_paneer", ingredients: ["पालक", "पनीर", "क्रीम"], method: "पालक प्युरी करून पनीर घाला." },
            { id: 33, title: "बेसन लाडू", category: "गोड", time: "60 min", imgKeyword: "laddu", ingredients: ["बेसन", "तूप", "पिठीसाखर"], method: "बेसन भाजून लाडू वळा." },
            { id: 34, title: "चकली", category: "न्याहारी", time: "60 min", imgKeyword: "chakli", ingredients: ["भाजणी", "तेल"], method: "चकली पाडून तळा." },
            { id: 35, title: "शंकरपाळी", category: "न्याहारी", time: "45 min", imgKeyword: "sweet", ingredients: ["मैदा", "साखर", "तूप"], method: "चौकोनी कापून तळा." },
            { id: 36, title: "आळू वडी", category: "न्याहारी", time: "45 min", imgKeyword: "snack", ingredients: ["आळू पाने", "बेसन", "चिंच"], method: "पानांना बेसन लावून रोल करा, वाफवा आणि तळा." },
            { id: 37, title: "सुरळीची वडी", category: "न्याहारी", time: "40 min", imgKeyword: "rolls", ingredients: ["बेसन", "ताक", "कोथिंबीर"], method: "मिश्रण शिजवून ताटावर थापा आणि रोल करा." },
            { id: 38, title: "कोथिंबीर वडी", category: "न्याहारी", time: "40 min", imgKeyword: "coriander", ingredients: ["कोथिंबीर", "बेसन", "तीळ"], method: "वाफवून तळा." },
            { id: 39, title: "रवा डोसा", category: "न्याहारी", time: "20 min", imgKeyword: "dosa", ingredients: ["रवा", "तांदूळ पीठ", "दही"], method: "पातळ भिजवून डोसे करा." },
            { id: 40, title: "दही वडा", category: "न्याहारी", time: "40 min", imgKeyword: "dahi_vada", ingredients: ["उडीद डाळ", "दही", "चिंच चटणी"], method: "वडे तळून पाण्यात टाका, नंतर दह्यात घाला." },
            { id: 41, title: "आमटी", category: "जेवण", time: "20 min", imgKeyword: "curry", ingredients: ["तूर डाळ", "गोडा मसाला", "चिंच-गूळ"], method: "डाळीला फोडणी द्या." },
            { id: 42, title: "कढी", category: "जेवण", time: "15 min", imgKeyword: "kadhi", ingredients: ["ताक", "बेसन", "कढीपत्ता"], method: "ताकात बेसन कालवून उकळा, फोडणी द्या." },
            { id: 43, title: "शेव भाजी", category: "जेवण", time: "25 min", imgKeyword: "spicy", ingredients: ["शेव", "कांदा मसाला रस्सा"], method: "रस्सा करून त्यात शेव सोडा." },
            { id: 44, title: "पातोडी रस्सा", category: "जेवण", time: "45 min", imgKeyword: "curry", ingredients: ["बेसन वड्या", "रस्सा"], method: "विदर्भाची स्पेशल भाजी." },
            { id: 45, title: "नारळी भात", category: "गोड", time: "30 min", imgKeyword: "sweet_rice", ingredients: ["तांदूळ", "नारळ", "साखर/गूळ"], method: "नारळी पौर्णिमा स्पेशल." },
            { id: 46, title: "सोलकढी", category: "चटणी", time: "15 min", imgKeyword: "drink", ingredients: ["कोकम", "नारळ दूध", "लसूण"], method: "पाचक आणि थंडगार." },
            { id: 47, title: "ठेचा", category: "चटणी", time: "10 min", imgKeyword: "chili", ingredients: ["मिरची", "लसूण", "शेंगदाणे"], method: "तव्यावर परतून ठेचा." },
            { id: 48, title: "झुणका", category: "जेवण", time: "20 min", imgKeyword: "besan", ingredients: ["बेसन", "कांदा", "लसूण"], method: "कोरडे बेसन परतून." },
            { id: 49, title: "बासुंदी", category: "गोड", time: "60 min", imgKeyword: "milk", ingredients: ["दूध", "साखर", "चारोळी"], method: "दूध आटवून घट्ट करा." },
            { id: 50, title: "पुरिया", category: "जेवण", time: "20 min", imgKeyword: "puri", ingredients: ["कणिक", "तेल"], method: "गरमागरम पुऱ्या तळा." }
        ];

        // --- Logic ---

        const recipeGrid = document.getElementById('recipeGrid');
        const searchInput = document.getElementById('searchInput');
        const categoryContainer = document.getElementById('categoryContainer');
        const noResults = document.getElementById('noResults');
        const modal = document.getElementById('recipeModal');
        
        // 1. Initialize
        function init() {
            renderCategories();
            renderRecipes(recipes);
        }

        // 2. Render Categories
        function renderCategories() {
            const categories = ["सर्व", ...new Set(recipes.map(r => r.category))];
            
            categoryContainer.innerHTML = categories.map((cat, index) => `
                <button onclick="filterCategory('${cat}', this)" 
                        class="px-5 py-2 rounded-full whitespace-nowrap text-sm font-bold transition-all
                        ${index === 0 ? 'bg-orange-600 text-white shadow-md' : 'bg-white text-gray-600 border border-gray-200'}">
                    ${cat}
                </button>
            `).join('');
        }

        // 3. Render Recipes
        function renderRecipes(data) {
            recipeGrid.innerHTML = '';
            if (data.length === 0) {
                noResults.classList.remove('hidden');
                return;
            }
            noResults.classList.add('hidden');

            data.forEach(recipe => {
                // Generate a consistent image URL based on keyword
                const imgUrl = `https://source.unsplash.com/400x300/?${recipe.imgKeyword},food`;
                
                const card = document.createElement('div');
                card.className = 'recipe-card bg-white rounded-2xl shadow-sm border border-gray-100 overflow-hidden cursor-pointer transition-transform duration-200';
                card.onclick = () => openModal(recipe);
                
                card.innerHTML = `
                    <div class="h-32 bg-gray-200 relative overflow-hidden">
                        <!-- Placeholder/Icon if image fails, but using Unsplash generic food keywords -->
                        <div class="absolute inset-0 flex items-center justify-center bg-orange-100 text-orange-300">
                             <i class="fas fa-utensils text-3xl"></i>
                        </div>
                        <img src="${imgUrl}" 
                             alt="${recipe.title}" 
                             class="w-full h-full object-cover relative z-10 hover:scale-110 transition-transform duration-500"
                             onerror="this.style.display='none'">
                    </div>
                    <div class="p-3">
                        <span class="text-[10px] font-bold text-orange-600 uppercase tracking-wider bg-orange-50 px-2 py-1 rounded-md">${recipe.category}</span>
                        <h3 class="font-bold text-gray-800 text-lg mt-1 leading-tight">${recipe.title}</h3>
                        <div class="flex items-center text-gray-400 text-xs mt-2">
                            <i class="far fa-clock mr-1"></i> ${recipe.time}
                        </div>
                    </div>
                `;
                recipeGrid.appendChild(card);
            });
        }

        // 4. Filtering Logic
        window.filterCategory = (category, btn) => {
            // Update active button style
            const buttons = categoryContainer.querySelectorAll('button');
            buttons.forEach(b => {
                b.className = 'px-5 py-2 rounded-full whitespace-nowrap text-sm font-bold transition-all bg-white text-gray-600 border border-gray-200';
            });
            btn.className = 'px-5 py-2 rounded-full whitespace-nowrap text-sm font-bold transition-all bg-orange-600 text-white shadow-md';

            // Filter data
            if (category === 'सर्व') {
                renderRecipes(recipes);
            } else {
                const filtered = recipes.filter(r => r.category === category);
                renderRecipes(filtered);
            }
        };

        // 5. Search Logic
        searchInput.addEventListener('input', (e) => {
            const term = e.target.value.toLowerCase();
            const filtered = recipes.filter(r => r.title.toLowerCase().includes(term));
            renderRecipes(filtered);
            
            // Reset category buttons visually
            const buttons = categoryContainer.querySelectorAll('button');
            buttons.forEach(b => b.classList.replace('bg-orange-600', 'bg-white'));
            buttons.forEach(b => b.classList.replace('text-white', 'text-gray-600'));
        });

        // 6. Modal Logic
        function openModal(recipe) {
            document.getElementById('modalTitle').innerText = recipe.title;
            document.getElementById('modalTime').innerText = recipe.time;
            document.getElementById('modalMethod').innerText = recipe.method;
            
            // Image
            const imgUrl = `https://source.unsplash.com/600x400/?${recipe.imgKeyword},food`;
            document.getElementById('modalImg').src = imgUrl;

            // Ingredients List
            const ingList = document.getElementById('modalIngredients');
            ingList.innerHTML = recipe.ingredients.map(ing => `<li>${ing}</li>`).join('');

            modal.classList.remove('hidden');
        }

        window.closeModal = () => {
            modal.classList.add('hidden');
        };

        // Start
        init();

    </script>
</body>
</html>
