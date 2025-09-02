
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chakra Organ Workflow System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
        }
        
        .chakra-gradient {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .card-hover {
            transition: all 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        
        .chakra-colors {
            --root: #dc2626;
            --sacral: #ea580c;
            --solar: #eab308;
            --heart: #16a34a;
            --throat: #2563eb;
            --third-eye: #7c3aed;
            --crown: #9333ea;
        }
        
        .root-color { background-color: var(--root); }
        .sacral-color { background-color: var(--sacral); }
        .solar-color { background-color: var(--solar); }
        .heart-color { background-color: var(--heart); }
        .throat-color { background-color: var(--throat); }
        
        .amplification-high { background-color: #dc2626; }
        .amplification-medium-high { background-color: #ea580c; }
        .amplification-medium { background-color: #eab308; }
        
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-purple-50 to-indigo-100 min-h-screen">
    <div class="container mx-auto px-4 py-8">
        <!-- Header -->
        <div class="text-center mb-8">
            <h1 class="text-4xl font-bold text-gray-800 mb-4">Bioplasm NLS Chakra Workflow System</h1>
            <p class="text-lg text-gray-600 max-w-2xl mx-auto">Professional chakra scanning and energy imprinting system for clinic use</p>
        </div>

        <!-- Navigation Header -->
        <div class="text-center mb-8">
            <div class="bg-white rounded-lg shadow-lg p-4 inline-block">
                <h2 class="text-2xl font-bold text-purple-600">Chakra Overview & Energy Cards</h2>
                <p class="text-gray-600 mt-2">Click on any chakra to view detailed information and available energy cards</p>
            </div>
        </div>

        <!-- Main Content -->
            <!-- Chakra Overview Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-12">
            <div class="chakra-card card-hover bg-white rounded-xl shadow-lg p-6 cursor-pointer border-l-4 border-red-500" onclick="showChakraDetails(0)">
                <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">🔴</span>
                    <h3 class="text-xl font-semibold text-gray-800">Root Chakra</h3>
                </div>
                <p class="text-gray-600 mb-2"><strong>Location:</strong> Base of spine</p>
                <p class="text-gray-600 mb-4"><strong>Focus:</strong> Security, Stability, Grounding</p>
                <div class="flex flex-wrap gap-2">
                    <span class="px-2 py-1 bg-red-100 text-red-700 rounded-full text-sm">Adrenal glands</span>
                    <span class="px-2 py-1 bg-red-100 text-red-700 rounded-full text-sm">Kidneys</span>
                    <span class="px-2 py-1 bg-red-100 text-red-700 rounded-full text-sm">+2 more</span>
                </div>
            </div>

            <div class="chakra-card card-hover bg-white rounded-xl shadow-lg p-6 cursor-pointer border-l-4 border-orange-500" onclick="showChakraDetails(1)">
                <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">🟠</span>
                    <h3 class="text-xl font-semibold text-gray-800">Sacral Chakra</h3>
                </div>
                <p class="text-gray-600 mb-2"><strong>Location:</strong> Lower abdomen</p>
                <p class="text-gray-600 mb-4"><strong>Focus:</strong> Creativity, Sexuality, Emotions</p>
                <div class="flex flex-wrap gap-2">
                    <span class="px-2 py-1 bg-orange-100 text-orange-700 rounded-full text-sm">Reproductive organs</span>
                    <span class="px-2 py-1 bg-orange-100 text-orange-700 rounded-full text-sm">Bladder</span>
                    <span class="px-2 py-1 bg-orange-100 text-orange-700 rounded-full text-sm">+1 more</span>
                </div>
            </div>

            <div class="chakra-card card-hover bg-white rounded-xl shadow-lg p-6 cursor-pointer border-l-4 border-yellow-500" onclick="showChakraDetails(2)">
                <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">🟡</span>
                    <h3 class="text-xl font-semibold text-gray-800">Solar Plexus</h3>
                </div>
                <p class="text-gray-600 mb-2"><strong>Location:</strong> Upper abdomen</p>
                <p class="text-gray-600 mb-4"><strong>Focus:</strong> Willpower, Self-Esteem, Energy</p>
                <div class="flex flex-wrap gap-2">
                    <span class="px-2 py-1 bg-yellow-100 text-yellow-700 rounded-full text-sm">Pancreas</span>
                    <span class="px-2 py-1 bg-yellow-100 text-yellow-700 rounded-full text-sm">Liver</span>
                    <span class="px-2 py-1 bg-yellow-100 text-yellow-700 rounded-full text-sm">+2 more</span>
                </div>
            </div>

            <div class="chakra-card card-hover bg-white rounded-xl shadow-lg p-6 cursor-pointer border-l-4 border-green-500" onclick="showChakraDetails(3)">
                <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">🟢</span>
                    <h3 class="text-xl font-semibold text-gray-800">Heart Chakra</h3>
                </div>
                <p class="text-gray-600 mb-2"><strong>Location:</strong> Center of chest</p>
                <p class="text-gray-600 mb-4"><strong>Focus:</strong> Love, Compassion, Immunity</p>
                <div class="flex flex-wrap gap-2">
                    <span class="px-2 py-1 bg-green-100 text-green-700 rounded-full text-sm">Heart</span>
                    <span class="px-2 py-1 bg-green-100 text-green-700 rounded-full text-sm">Lungs</span>
                    <span class="px-2 py-1 bg-green-100 text-green-700 rounded-full text-sm">+2 more</span>
                </div>
            </div>

            <div class="chakra-card card-hover bg-white rounded-xl shadow-lg p-6 cursor-pointer border-l-4 border-blue-500" onclick="showChakraDetails(4)">
                <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">🔵</span>
                    <h3 class="text-xl font-semibold text-gray-800">Throat Chakra</h3>
                </div>
                <p class="text-gray-600 mb-2"><strong>Location:</strong> Neck</p>
                <p class="text-gray-600 mb-4"><strong>Focus:</strong> Communication, Truth</p>
                <div class="flex flex-wrap gap-2">
                    <span class="px-2 py-1 bg-blue-100 text-blue-700 rounded-full text-sm">Thyroid</span>
                    <span class="px-2 py-1 bg-blue-100 text-blue-700 rounded-full text-sm">Vocal cords</span>
                    <span class="px-2 py-1 bg-blue-100 text-blue-700 rounded-full text-sm">+2 more</span>
                </div>
            </div>

            <div class="chakra-card card-hover bg-white rounded-xl shadow-lg p-6 cursor-pointer border-l-4 border-purple-500" onclick="showChakraDetails(5)">
                <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">🟣</span>
                    <h3 class="text-xl font-semibold text-gray-800">Third Eye Chakra</h3>
                </div>
                <p class="text-gray-600 mb-2"><strong>Location:</strong> Forehead</p>
                <p class="text-gray-600 mb-4"><strong>Focus:</strong> Intuition, Insight, Clarity</p>
                <div class="flex flex-wrap gap-2">
                    <span class="px-2 py-1 bg-purple-100 text-purple-700 rounded-full text-sm">Pituitary</span>
                    <span class="px-2 py-1 bg-purple-100 text-purple-700 rounded-full text-sm">Pineal</span>
                    <span class="px-2 py-1 bg-purple-100 text-purple-700 rounded-full text-sm">+1 more</span>
                </div>
            </div>

            <div class="chakra-card card-hover bg-white rounded-xl shadow-lg p-6 cursor-pointer border-l-4 border-violet-500" onclick="showChakraDetails(6)">
                <div class="flex items-center mb-4">
                    <span class="text-2xl mr-3">⚪</span>
                    <h3 class="text-xl font-semibold text-gray-800">Crown Chakra</h3>
                </div>
                <p class="text-gray-600 mb-2"><strong>Location:</strong> Top of head</p>
                <p class="text-gray-600 mb-4"><strong>Focus:</strong> Spiritual Connection, Consciousness</p>
                <div class="flex flex-wrap gap-2">
                    <span class="px-2 py-1 bg-violet-100 text-violet-700 rounded-full text-sm">Pineal Gland</span>
                    <span class="px-2 py-1 bg-violet-100 text-violet-700 rounded-full text-sm">Brain</span>
                    <span class="px-2 py-1 bg-violet-100 text-violet-700 rounded-full text-sm">+1 more</span>
                </div>
            </div>

            <!-- Detailed Chakra View -->
        <div id="chakraDetails" class="hidden fade-in">
            <div class="bg-white rounded-xl shadow-lg p-8 mb-8">
                <div class="flex items-center justify-between mb-6">
                    <div class="flex items-center">
                        <span id="detailChakraEmoji" class="text-3xl mr-4"></span>
                        <h2 id="detailChakraName" class="text-3xl font-bold text-gray-800"></h2>
                    </div>
                    <button onclick="hideChakraDetails()" class="px-4 py-2 bg-gray-200 hover:bg-gray-300 rounded-lg transition-colors">
                        ← Back to Overview
                    </button>
                </div>
                
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                    <div>
                        <h3 class="text-xl font-semibold text-gray-800 mb-4">Chakra Information</h3>
                        <div class="space-y-3">
                            <p><strong class="text-gray-700">Location:</strong> <span id="detailLocation" class="text-gray-600"></span></p>
                            <div>
                                <strong class="text-gray-700">Associated Organs:</strong>
                                <div id="detailOrgans" class="flex flex-wrap gap-2 mt-2"></div>
                            </div>
                            <div>
                                <strong class="text-gray-700">Emotional Aspects:</strong>
                                <div id="detailEmotions" class="flex flex-wrap gap-2 mt-2"></div>
                            </div>
                        </div>
                    </div>
                    
                    <div>
                        <h3 class="text-xl font-semibold text-gray-800 mb-4">Energy Cards Available</h3>
                        <p class="text-gray-600 mb-4">Click on any card to view detailed information and start the energy imprinting process.</p>
                        <div class="text-sm text-gray-500">
                            <span class="inline-block w-3 h-3 amplification-high rounded-full mr-2"></span>High Amplification
                            <span class="inline-block w-3 h-3 amplification-medium-high rounded-full mr-2 ml-4"></span>Medium-High
                            <span class="inline-block w-3 h-3 amplification-medium rounded-full mr-2 ml-4"></span>Medium
                        </div>
                    </div>
                </div>
            </div>

            <!-- Energy Cards Grid -->
            <div id="energyCardsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Energy cards will be populated here -->
            </div>
        </div>





        <!-- Energy Card Modal -->
        <div id="cardModal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50 p-4">
            <div class="bg-white rounded-xl shadow-2xl max-w-md w-full p-6">
                <div class="flex items-center justify-between mb-4">
                    <h3 id="modalCardName" class="text-xl font-bold text-gray-800"></h3>
                    <button onclick="closeCardModal()" class="text-gray-400 hover:text-gray-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                        </svg>
                    </button>
                </div>
                
                <div class="space-y-4">
                    <div>
                        <p class="text-sm text-gray-500">Target Body Part</p>
                        <p id="modalBodyPart" class="font-medium text-gray-800"></p>
                    </div>
                    <div>
                        <p class="text-sm text-gray-500">Etalon Focus</p>
                        <p id="modalEtalon" class="font-medium text-gray-800"></p>
                    </div>
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <p class="text-sm text-gray-500">Imprint Time</p>
                            <p id="modalTime" class="font-medium text-gray-800"></p>
                        </div>
                        <div>
                            <p class="text-sm text-gray-500">Amplification</p>
                            <div class="flex items-center">
                                <div id="modalAmpColor" class="w-3 h-3 rounded-full mr-2"></div>
                                <p id="modalAmplification" class="font-medium text-gray-800"></p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="mt-6 pt-4 border-t">
                    <button id="startImprint" class="w-full bg-gradient-to-r from-purple-600 to-indigo-600 text-white py-3 px-4 rounded-lg font-medium hover:from-purple-700 hover:to-indigo-700 transition-all">
                        Start Energy Imprinting
                    </button>
                </div>
            </div>
        </div>

        <!-- Imprinting Progress Modal -->
        <div id="progressModal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50 p-4">
            <div class="bg-white rounded-xl shadow-2xl max-w-md w-full p-6 text-center">
                <div class="mb-4">
                    <div class="w-16 h-16 mx-auto mb-4 relative">
                        <svg class="w-16 h-16 transform -rotate-90" viewBox="0 0 64 64">
                            <circle cx="32" cy="32" r="28" stroke="#e5e7eb" stroke-width="4" fill="none"/>
                            <circle id="progressCircle" cx="32" cy="32" r="28" stroke="#8b5cf6" stroke-width="4" fill="none" 
                                    stroke-dasharray="175.929" stroke-dashoffset="175.929" class="transition-all duration-1000"/>
                        </svg>
                        <div class="absolute inset-0 flex items-center justify-center">
                            <span id="progressPercent" class="text-lg font-bold text-purple-600">0%</span>
                        </div>
                    </div>
                </div>
                <h3 class="text-xl font-bold text-gray-800 mb-2">Energy Imprinting in Progress</h3>
                <p id="progressCardName" class="text-gray-600 mb-4"></p>
                <p class="text-sm text-gray-500">Please remain focused and relaxed during the process</p>
                <div id="progressTime" class="text-2xl font-bold text-purple-600 mt-4"></div>
            </div>
        </div>
    </div>

    <script>
        const chakraData = [
            {
                "Chakra": "Root (Muladhara)",
                "Location": "Base of spine",
                "Organs": ["Adrenal glands", "Kidneys", "Colon", "Lower spine"],
                "Emotions": ["Security", "Stability", "Survival", "Grounding"],
                "Color": "root-color",
                "Emoji": "🔴",
                "Energy_Cards": [
                    {"Name": "Adrenal Support", "Body_Part": "Adrenal Glands", "Etalon": "Cortex / Cortisol Production", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Kidney Function", "Body_Part": "Kidneys", "Etalon": "Nephrons / Filtration", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Root Chakra Energetic Pattern", "Body_Part": "Base of Spine", "Etalon": "Chakra Energy Field", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Electrolyte Balance", "Body_Part": "Systemic", "Etalon": "Sodium/Potassium Levels", "Imprint_Time": "60 sec", "Amplification": "Medium"}
                ]
            },
            {
                "Chakra": "Sacral (Svadhisthana)",
                "Location": "Lower abdomen",
                "Organs": ["Reproductive organs", "Bladder", "Pelvis"],
                "Emotions": ["Creativity", "Sexuality", "Emotions", "Relationships"],
                "Color": "sacral-color",
                "Emoji": "🟠",
                "Energy_Cards": [
                    {"Name": "Sacral Chakra Energetic Pattern", "Body_Part": "Lower Abdomen", "Etalon": "Chakra Energy Field", "Imprint_Time": "90 sec", "Amplification": "Medium-High"},
                    {"Name": "Reproductive Organ Support", "Body_Part": "Ovaries/Testes", "Etalon": "Gonadal Cells / Hormone Production", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Hormone Balance", "Body_Part": "Systemic", "Etalon": "Estrogen/Testosterone Levels", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Emotional Trauma Release", "Body_Part": "Limbic System", "Etalon": "Energetic Imprint of Past Trauma", "Imprint_Time": "60 sec", "Amplification": "Medium"}
                ]
            },
            {
                "Chakra": "Solar Plexus (Manipura)",
                "Location": "Upper abdomen",
                "Organs": ["Pancreas", "Liver", "Stomach", "Digestive organs"],
                "Emotions": ["Willpower", "Self-Esteem", "Digestion", "Energy"],
                "Color": "solar-color",
                "Emoji": "🟡",
                "Energy_Cards": [
                    {"Name": "Pancreatic Function", "Body_Part": "Pancreas", "Etalon": "Beta & Alpha Cells / Insulin Production", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Liver Detox", "Body_Part": "Liver", "Etalon": "Hepatocytes / Detox Pathways", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Fat Metabolism Boost", "Body_Part": "Adipose Tissue", "Etalon": "Lipolysis Markers", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Solar Plexus Energetic Pattern", "Body_Part": "Upper Abdomen", "Etalon": "Chakra Energy Field", "Imprint_Time": "90 sec", "Amplification": "High"}
                ]
            },
            {
                "Chakra": "Heart (Anahata)",
                "Location": "Center of chest",
                "Organs": ["Heart", "Lungs", "Thymus", "Circulatory system"],
                "Emotions": ["Love", "Compassion", "Immunity", "Relationships"],
                "Color": "heart-color",
                "Emoji": "🟢",
                "Energy_Cards": [
                    {"Name": "Heart/Cardiovascular Support", "Body_Part": "Heart / Arteries", "Etalon": "Cardiac Muscle / Endothelium", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Lung Support", "Body_Part": "Lungs", "Etalon": "Alveoli / Airflow Regulation", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Thymus Support", "Body_Part": "Thymus", "Etalon": "T-Lymphocyte Production", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Heart Chakra Energetic Pattern", "Body_Part": "Chest Center", "Etalon": "Chakra Energy Field", "Imprint_Time": "90 sec", "Amplification": "High"}
                ]
            },
            {
                "Chakra": "Throat (Vishuddha)",
                "Location": "Neck",
                "Organs": ["Thyroid", "Parathyroid", "Vocal cords", "Cervical region"],
                "Emotions": ["Communication", "Self-expression", "Truth"],
                "Color": "throat-color",
                "Emoji": "🔵",
                "Energy_Cards": [
                    {"Name": "Thyroid Activation", "Body_Part": "Thyroid Gland", "Etalon": "Follicular Cells / Hormone Production", "Imprint_Time": "90 sec", "Amplification": "High"},
                    {"Name": "Voice / Throat Support", "Body_Part": "Vocal Cords", "Etalon": "Laryngeal Muscle Function", "Imprint_Time": "90 sec", "Amplification": "Medium-High"},
                    {"Name": "Throat Chakra Energetic Pattern", "Body_Part": "Neck", "Etalon": "Chakra Energy Field", "Imprint_Time": "90 sec", "Amplification": "Medium-High"}
                ]
            },
            {
                "Chakra": "Third Eye (Ajna)",
                "Location": "Forehead",
                "Organs": ["Pituitary", "Pineal", "Brain"],
                "Emotions": ["Intuition", "Insight", "Mental Clarity"],
                "Color": "bg-purple-600",
                "Emoji": "🟣",
                "Energy_Cards": [
                    {"Name": "Pituitary Support", "Body_Part": "Pituitary Gland", "Etalon": "Hormone Secretion", "Imprint_Time": "90 sec", "Amplification": "Medium"},
                    {"Name": "Pineal Support", "Body_Part": "Pineal Gland", "Etalon": "Melatonin Regulation", "Imprint_Time": "90 sec", "Amplification": "Medium"},
                    {"Name": "Brain / Cognitive Support", "Body_Part": "Brain", "Etalon": "Neuronal Energy Balance", "Imprint_Time": "90 sec", "Amplification": "Medium"},
                    {"Name": "Third Eye Chakra Energetic Pattern", "Body_Part": "Forehead", "Etalon": "Chakra Energy Field", "Imprint_Time": "90 sec", "Amplification": "Medium"}
                ]
            },
            {
                "Chakra": "Crown (Sahasrara)",
                "Location": "Top of head",
                "Organs": ["Pineal Gland", "Brain", "Central Nervous System"],
                "Emotions": ["Spiritual Connection", "Consciousness", "Higher Awareness"],
                "Color": "bg-violet-600",
                "Emoji": "⚪",
                "Energy_Cards": [
                    {"Name": "Crown Chakra Energetic Pattern", "Body_Part": "Top of Head", "Etalon": "Chakra Energy Field", "Imprint_Time": "90 sec", "Amplification": "Medium"},
                    {"Name": "Pineal Activation", "Body_Part": "Pineal Gland", "Etalon": "Melatonin / Circadian Rhythm", "Imprint_Time": "90 sec", "Amplification": "Medium"},
                    {"Name": "Meditation / Spiritual Imprints", "Body_Part": "Systemic", "Etalon": "Energetic Consciousness Field", "Imprint_Time": "90 sec", "Amplification": "Medium"}
                ]
            }
        ];

        let currentChakra = null;
        let imprintTimer = null;

        function showChakraDetails(chakraIndex) {
            currentChakra = chakraData[chakraIndex];
            
            // Update chakra details
            document.getElementById('detailChakraName').textContent = currentChakra.Chakra;
            document.getElementById('detailLocation').textContent = currentChakra.Location;
            document.getElementById('detailChakraEmoji').textContent = currentChakra.Emoji;
            
            // Update organs
            const organsContainer = document.getElementById('detailOrgans');
            organsContainer.innerHTML = '';
            currentChakra.Organs.forEach(organ => {
                const span = document.createElement('span');
                span.className = 'px-3 py-1 bg-gray-100 text-gray-700 rounded-full text-sm';
                span.textContent = organ;
                organsContainer.appendChild(span);
            });
            
            // Update emotions
            const emotionsContainer = document.getElementById('detailEmotions');
            emotionsContainer.innerHTML = '';
            currentChakra.Emotions.forEach(emotion => {
                const span = document.createElement('span');
                span.className = 'px-3 py-1 bg-purple-100 text-purple-700 rounded-full text-sm';
                span.textContent = emotion;
                emotionsContainer.appendChild(span);
            });
            
            // Update energy cards
            const cardsGrid = document.getElementById('energyCardsGrid');
            cardsGrid.innerHTML = '';
            currentChakra.Energy_Cards.forEach((card, index) => {
                const cardElement = document.createElement('div');
                const ampClass = getAmplificationClass(card.Amplification);
                cardElement.className = 'bg-white rounded-lg shadow-md p-4 cursor-pointer card-hover border-l-4 min-h-[180px] flex flex-col justify-between';
                cardElement.style.borderLeftColor = getAmplificationColor(card.Amplification);
                cardElement.onclick = () => showCardModal(card);
                
                cardElement.innerHTML = `
                    <div class="flex-1">
                        <div class="flex items-start justify-between mb-3">
                            <h4 class="font-semibold text-gray-800 text-sm leading-tight flex-1 pr-2 break-words">${card.Name}</h4>
                            <div class="flex items-center flex-shrink-0 ml-2">
                                <div class="w-3 h-3 ${ampClass} rounded-full"></div>
                            </div>
                        </div>
                        <div class="text-xs text-gray-500 mb-3 font-medium">${card.Amplification} Amplification</div>
                        
                        <div class="space-y-2 mb-4">
                            <div class="text-xs text-gray-600">
                                <span class="font-semibold text-gray-700 block mb-1">Target:</span>
                                <span class="break-words leading-relaxed">${card.Body_Part}</span>
                            </div>
                            <div class="text-xs text-gray-600">
                                <span class="font-semibold text-gray-700 block mb-1">Focus:</span>
                                <span class="break-words leading-relaxed">${card.Etalon}</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="flex justify-between items-center pt-3 border-t border-gray-100 mt-auto">
                        <span class="text-purple-600 font-semibold text-sm">${card.Imprint_Time}</span>
                        <span class="px-3 py-1 bg-purple-100 text-purple-700 rounded-full text-xs font-medium whitespace-nowrap">Start Session</span>
                    </div>
                `;
                cardsGrid.appendChild(cardElement);
            });
            
            // Show details section
            document.getElementById('chakraDetails').classList.remove('hidden');
            document.getElementById('chakraDetails').scrollIntoView({ behavior: 'smooth' });
        }

        function hideChakraDetails() {
            document.getElementById('chakraDetails').classList.add('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function getAmplificationClass(amplification) {
            switch(amplification) {
                case 'High': return 'amplification-high';
                case 'Medium-High': return 'amplification-medium-high';
                case 'Medium': return 'amplification-medium';
                default: return 'amplification-medium';
            }
        }

        function getAmplificationColor(amplification) {
            switch(amplification) {
                case 'High': return '#dc2626';
                case 'Medium-High': return '#ea580c';
                case 'Medium': return '#eab308';
                default: return '#eab308';
            }
        }

        function showCardModal(card) {
            document.getElementById('modalCardName').textContent = card.Name;
            document.getElementById('modalBodyPart').textContent = card.Body_Part;
            document.getElementById('modalEtalon').textContent = card.Etalon;
            document.getElementById('modalTime').textContent = card.Imprint_Time;
            document.getElementById('modalAmplification').textContent = card.Amplification;
            document.getElementById('modalAmpColor').className = `w-3 h-3 rounded-full mr-2 ${getAmplificationClass(card.Amplification)}`;
            
            document.getElementById('startImprint').onclick = () => startImprinting(card);
            document.getElementById('cardModal').classList.remove('hidden');
            document.getElementById('cardModal').classList.add('flex');
        }

        function closeCardModal() {
            document.getElementById('cardModal').classList.add('hidden');
            document.getElementById('cardModal').classList.remove('flex');
        }

        function startImprinting(card) {
            closeCardModal();
            
            // Show progress modal
            document.getElementById('progressCardName').textContent = card.Name;
            document.getElementById('progressModal').classList.remove('hidden');
            document.getElementById('progressModal').classList.add('flex');
            
            // Parse time (remove 'sec' and convert to number)
            const timeInSeconds = parseInt(card.Imprint_Time.replace(' sec', ''));
            let currentTime = timeInSeconds;
            let progress = 0;
            
            // Update progress every second
            imprintTimer = setInterval(() => {
                progress = ((timeInSeconds - currentTime) / timeInSeconds) * 100;
                
                // Update progress circle
                const circumference = 175.929;
                const offset = circumference - (progress / 100) * circumference;
                document.getElementById('progressCircle').style.strokeDashoffset = offset;
                
                // Update percentage
                document.getElementById('progressPercent').textContent = Math.round(progress) + '%';
                
                // Update time display
                document.getElementById('progressTime').textContent = currentTime + 's';
                
                currentTime--;
                
                if (currentTime < 0) {
                    clearInterval(imprintTimer);
                    completeImprinting(card);
                }
            }, 1000);
        }

        function completeImprinting(card) {
            // Update final display
            document.getElementById('progressPercent').textContent = '100%';
            document.getElementById('progressTime').textContent = 'Complete!';
            
            setTimeout(() => {
                document.getElementById('progressModal').classList.add('hidden');
                document.getElementById('progressModal').classList.remove('flex');
                
                // Show completion message
                alert(`Energy imprinting complete for ${card.Name}! The energetic pattern has been successfully integrated.`);
            }, 1500);
        }



        // Close modals when clicking outside
        document.getElementById('cardModal').addEventListener('click', (e) => {
            if (e.target === document.getElementById('cardModal')) {
                closeCardModal();
            }
        });

        // Footer modal functionality
        function showFooterModal(type) {
            document.getElementById('footerModalTitle').textContent = getModalTitle(type);
            document.getElementById('footerModalContent').innerHTML = getModalContent(type);
            document.getElementById('footerModal').classList.remove('hidden');
            document.getElementById('footerModal').classList.add('flex');
        }

        function closeFooterModal() {
            document.getElementById('footerModal').classList.add('hidden');
            document.getElementById('footerModal').classList.remove('flex');
        }

        function getModalTitle(type) {
            switch(type) {
                case 'privacy': return 'Privacy Policy';
                case 'terms': return 'Terms of Service';
                case 'disclaimer': return 'Medical Disclaimer';
                default: return '';
            }
        }

        function getModalContent(type) {
            switch(type) {
                case 'privacy':
                    return `
                        <div class="space-y-4 text-sm text-gray-700">
                            <p><strong>Effective Date:</strong> January 1, 2025</p>
                            
                            <h4 class="font-semibold text-gray-800">Information We Collect</h4>
                            <p>Anavrin Wellness collects information you provide directly to us, such as when you create an account, use our Bioplasm NLS services, or contact us for support. This may include:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Personal identification information (name, email, phone number)</li>
                                <li>Health and wellness information related to chakra scanning sessions</li>
                                <li>Session notes and energy imprinting records</li>
                                <li>Payment and billing information</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">How We Use Your Information</h4>
                            <p>We use the information we collect to:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Provide and improve our wellness services</li>
                                <li>Maintain accurate session records and treatment history</li>
                                <li>Communicate with you about appointments and services</li>
                                <li>Process payments and manage your account</li>
                                <li>Comply with legal and regulatory requirements</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Information Sharing</h4>
                            <p>We do not sell, trade, or otherwise transfer your personal information to third parties without your consent, except:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>When required by law or legal process</li>
                                <li>To protect our rights, property, or safety</li>
                                <li>With your healthcare providers when authorized by you</li>
                                <li>With service providers who assist in our operations (under strict confidentiality agreements)</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Data Security</h4>
                            <p>We implement appropriate security measures to protect your personal information against unauthorized access, alteration, disclosure, or destruction. All health information is stored in compliance with applicable privacy regulations.</p>

                            <h4 class="font-semibold text-gray-800">Your Rights</h4>
                            <p>You have the right to:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Access and review your personal information</li>
                                <li>Request corrections to inaccurate information</li>
                                <li>Request deletion of your information (subject to legal requirements)</li>
                                <li>Opt-out of marketing communications</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Contact Us</h4>
                            <p>If you have questions about this Privacy Policy, please contact us at privacy@anavrinwellness.com or call our office during business hours.</p>
                        </div>
                    `;
                case 'terms':
                    return `
                        <div class="space-y-4 text-sm text-gray-700">
                            <p><strong>Effective Date:</strong> January 1, 2025</p>
                            
                            <h4 class="font-semibold text-gray-800">Acceptance of Terms</h4>
                            <p>By using Anavrin Wellness services, including our Bioplasm NLS chakra scanning and energy imprinting systems, you agree to be bound by these Terms of Service.</p>

                            <h4 class="font-semibold text-gray-800">Services Description</h4>
                            <p>Anavrin Wellness provides alternative wellness services including:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Bioplasm NLS chakra scanning and analysis</li>
                                <li>Energy imprinting and balancing sessions</li>
                                <li>Wellness consultations and recommendations</li>
                                <li>Educational resources on energy medicine</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Client Responsibilities</h4>
                            <p>As a client, you agree to:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Provide accurate health and contact information</li>
                                <li>Arrive on time for scheduled appointments</li>
                                <li>Follow pre-session preparation guidelines</li>
                                <li>Inform us of any changes in your health status</li>
                                <li>Pay for services according to our payment terms</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Cancellation Policy</h4>
                            <p>Appointments may be cancelled or rescheduled with at least 24 hours notice. Late cancellations or no-shows may be subject to fees as outlined in our fee schedule.</p>

                            <h4 class="font-semibold text-gray-800">Limitation of Liability</h4>
                            <p>Anavrin Wellness shall not be liable for any indirect, incidental, special, or consequential damages arising from the use of our services. Our total liability shall not exceed the amount paid for services.</p>

                            <h4 class="font-semibent text-gray-800">Intellectual Property</h4>
                            <p>All content, including the Bioplasm NLS workflow system, energy card databases, and educational materials, are proprietary to Anavrin Wellness and protected by copyright law.</p>

                            <h4 class="font-semibold text-gray-800">Modifications</h4>
                            <p>We reserve the right to modify these terms at any time. Changes will be effective immediately upon posting. Continued use of our services constitutes acceptance of modified terms.</p>

                            <h4 class="font-semibold text-gray-800">Governing Law</h4>
                            <p>These terms are governed by the laws of the jurisdiction where Anavrin Wellness operates. Any disputes shall be resolved through binding arbitration.</p>
                        </div>
                    `;
                case 'disclaimer':
                    return `
                        <div class="space-y-4 text-sm text-gray-700">
                            <div class="bg-yellow-50 border border-yellow-200 rounded-lg p-4">
                                <p class="font-semibold text-yellow-800">IMPORTANT MEDICAL DISCLAIMER</p>
                                <p class="text-yellow-700">Please read this disclaimer carefully before using Anavrin Wellness services.</p>
                            </div>
                            
                            <h4 class="font-semibold text-gray-800">Not Medical Treatment</h4>
                            <p>The services provided by Anavrin Wellness, including Bioplasm NLS chakra scanning and energy imprinting, are <strong>not medical treatments</strong> and are not intended to diagnose, treat, cure, or prevent any disease or medical condition.</p>

                            <h4 class="font-semibold text-gray-800">Alternative Wellness Approach</h4>
                            <p>Our services represent alternative wellness approaches based on energy medicine principles. These methods are:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Complementary to, not replacements for, conventional medical care</li>
                                <li>Based on traditional energy healing concepts</li>
                                <li>Intended for wellness and relaxation purposes</li>
                                <li>Not scientifically proven by conventional medical standards</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Consult Your Healthcare Provider</h4>
                            <p>You should always:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Consult with qualified healthcare professionals for medical concerns</li>
                                <li>Continue prescribed medical treatments and medications</li>
                                <li>Seek immediate medical attention for serious health issues</li>
                                <li>Inform your doctor about any alternative wellness services you receive</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">No Guarantees</h4>
                            <p>Anavrin Wellness makes no guarantees regarding:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>Specific health outcomes or improvements</li>
                                <li>Effectiveness for any particular condition</li>
                                <li>Results that may vary between individuals</li>
                                <li>Timeline for any perceived benefits</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Individual Responsibility</h4>
                            <p>By using our services, you acknowledge that:</p>
                            <ul class="list-disc pl-5 space-y-1">
                                <li>You are responsible for your own health decisions</li>
                                <li>You understand the experimental nature of energy medicine</li>
                                <li>You will not rely solely on our services for health concerns</li>
                                <li>You assume all risks associated with alternative wellness approaches</li>
                            </ul>

                            <h4 class="font-semibold text-gray-800">Emergency Situations</h4>
                            <p class="bg-red-50 border border-red-200 rounded p-3 text-red-700">
                                <strong>In case of medical emergency, call 911 or go to the nearest emergency room immediately. Do not delay seeking emergency medical care.</strong>
                            </p>
                        </div>
                    `;
                default:
                    return '';
            }
        }

        // Close footer modal when clicking outside
        document.addEventListener('DOMContentLoaded', function() {
            document.getElementById('footerModal').addEventListener('click', (e) => {
                if (e.target === document.getElementById('footerModal')) {
                    closeFooterModal();
                }
            });
        });
    </script>

    <!-- Footer Modal -->
    <div id="footerModal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50 p-4">
        <div class="bg-white rounded-xl shadow-2xl max-w-4xl w-full max-h-[80vh] overflow-hidden">
            <div class="flex items-center justify-between p-6 border-b">
                <h3 id="footerModalTitle" class="text-2xl font-bold text-gray-800"></h3>
                <button onclick="closeFooterModal()" class="text-gray-400 hover:text-gray-600">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <div id="footerModalContent" class="p-6 overflow-y-auto max-h-[60vh]">
                <!-- Content will be populated by JavaScript -->
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white mt-16">
        <div class="container mx-auto px-4 py-12">
            <!-- Main Footer Content -->
            <div class="mb-8">
                <!-- Footer content removed as requested -->
            </div>

            <!-- Legal Links -->
            <div class="border-t border-gray-700 pt-8">
                <div class="flex flex-col md:flex-row justify-between items-center space-y-4 md:space-y-0">
                    <div class="flex flex-wrap justify-center md:justify-start gap-6 text-sm">
                        <button onclick="showFooterModal('privacy')" class="text-gray-300 hover:text-white transition-colors cursor-pointer">
                            Privacy Policy
                        </button>
                        <button onclick="showFooterModal('terms')" class="text-gray-300 hover:text-white transition-colors cursor-pointer">
                            Terms of Service
                        </button>
                        <button onclick="showFooterModal('disclaimer')" class="text-gray-300 hover:text-white transition-colors cursor-pointer">
                            Medical Disclaimer
                        </button>
                    </div>
                    <div class="text-center md:text-right">
                        <p class="text-sm text-gray-400">
                            © 2025 Anavrin Wellness. All Rights Reserved.
                        </p>
                        <p class="text-xs text-gray-500 mt-1">
                            Created by Anavrin Wellness • Professional Wellness Technology
                        </p>
                    </div>
                </div>
            </div>

            <!-- Additional Disclaimer -->
            <div class="mt-8 p-4 bg-gray-800 rounded-lg">
                <p class="text-xs text-gray-400 text-center leading-relaxed">
                    <strong>Important:</strong> The Bioplasm NLS system and energy imprinting services are intended for wellness and educational purposes only. 
                    These services are not medical treatments and should not replace professional medical care. 
                    Always consult with qualified healthcare providers for medical concerns.
                </p>
            </div>
        </div>
    </footer>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'978d300ef01cbd1a',t:'MTc1NjgxODAwMC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
