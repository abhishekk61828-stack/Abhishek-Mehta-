<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SouthDelhiHomes | Buy, Rent & PG Listings</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .hero-bg {
            background: linear-gradient(rgba(15, 23, 42, 0.75), rgba(15, 23, 42, 0.75)), 
                        url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased">

    <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <div class="flex items-center space-x-2">
                <i class="fa-solid me-2 fa-building-user text-indigo-600 text-2xl"></i>
                <span class="text-2xl font-bold tracking-tight text-slate-900">SouthDelhi<span class="text-indigo-600">Homes</span></span>
            </div>
            
            <nav class="hidden md:flex items-center space-x-8 text-sm font-semibold text-slate-600">
                <a href="#featured" class="hover:text-indigo-600 transition">Featured Properties</a>
                <a href="#featured" class="hover:text-indigo-600 transition">Buy</a>
                <a href="#featured" class="hover:text-indigo-600 transition">Rent</a>
                <a href="#featured" class="hover:text-indigo-600 transition">PGs & Co-Living</a>
            </nav>

            <a href="#list-property" class="bg-indigo-600 hover:bg-indigo-700 text-white font-medium px-5 py-2.5 rounded-lg shadow-sm transition-all duration-200">
                + List Your Property
            </a>
        </div>
    </header>

    <section class="hero-bg text-white py-24 px-4 sm:px-6 lg:px-8 text-center">
        <div class="max-w-4xl mx-auto space-y-6">
            <h1 class="text-4xl md:text-5xl font-extrabold tracking-tight">
                Find Your Ideal Home in South Delhi
            </h1>
            <p class="text-lg md:text-xl text-slate-200">
                Premium Builder Floors, Rental Apartments & Verified PGs in Greater Kailash, Saket, Hauz Khas & More.
            </p>

            <div class="bg-white p-4 rounded-xl shadow-xl max-w-3xl mx-auto text-slate-800 flex flex-col md:flex-row gap-3">
                <select class="p-3 border rounded-md bg-slate-50 focus:ring-2 focus:ring-indigo-500 outline-none text-sm">
                    <option value="">Listing Type</option>
                    <option value="sale">For Sale</option>
                    <option value="rent">For Rent</option>
                    <option value="pg">PG / Co-Living</option>
                </select>

                <select class="p-3 border rounded-md bg-slate-50 focus:ring-2 focus:ring-indigo-500 outline-none text-sm">
                    <option value="">Select Location</option>
                    <option value="gk">Greater Kailash (GK 1 & 2)</option>
                    <option value="saket">Saket</option>
                    <option value="hauz-khas">Hauz Khas</option>
                    <option value="vasant-vihar">Vasant Vihar</option>
                    <option value="def-col">Defence Colony</option>
                    <option value="lajpat-nagar">Lajpat Nagar</option>
                </select>

                <button class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold px-6 py-3 rounded-md transition flex items-center justify-center gap-2">
                    <i class="fa-solid fa-magnifying-glass"></i> Search
                </button>
            </div>
        </div>
    </section>

    <section id="featured" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="flex justify-between items-end mb-8">
            <div>
                <h2 class="text-3xl font-bold text-slate-900">Featured Listings</h2>
                <p class="text-slate-500 mt-1">Explore hand-picked properties across prime South Delhi locations.</p>
            </div>
            <a href="#" class="text-indigo-600 font-semibold hover:underline hidden sm:block">View All →</a>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-xl shadow-md overflow-hidden border border-slate-100 hover:shadow-lg transition">
                <div class="relative">
                    <img src="https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?auto=format&fit=crop&w=600&q=80" alt="Builder Floor" class="w-full h-48 object-cover">
                    <span class="absolute top-3 left-3 bg-emerald-600 text-white text-xs font-bold px-3 py-1 rounded-full uppercase">For Sale</span>
                </div>
                <div class="p-5 space-y-3">
                    <div class="text-xl font-bold text-slate-900">₹ 4.25 Cr</div>
                    <h3 class="font-semibold text-slate-800 text-lg">3 BHK Luxury Builder Floor</h3>
                    <p class="text-slate-500 text-sm"><i class="fa-solid fa-location-dot text-red-500 mr-1"></i> Greater Kailash I, New Delhi</p>
                    <div class="flex justify-between text-xs text-slate-500 pt-3 border-t">
                        <span><i class="fa-solid fa-bed mr-1"></i> 3 Beds</span>
                        <span><i class="fa-solid fa-bath mr-1"></i> 3 Baths</span>
                        <span><i class="fa-solid fa-ruler-combined mr-1"></i> 1,800 sq.ft</span>
                    </div>
                </div>
            </div>

            <div class="bg-white rounded-xl shadow-md overflow-hidden border border-slate-100 hover:shadow-lg transition">
                <div class="relative">
                    <img src="https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?auto=format&fit=crop&w=600&q=80" alt="Apartment Rent" class="w-full h-48 object-cover">
                    <span class="absolute top-3 left-3 bg-indigo-600 text-white text-xs font-bold px-3 py-1 rounded-full uppercase">For Rent</span>
                </div>
                <div class="p-5 space-y-3">
                    <div class="text-xl font-bold text-slate-900">₹ 45,000 <span class="text-sm font-normal text-slate-500">/month</span></div>
                    <h3 class="font-semibold text-slate-800 text-lg">Fully Furnished 2 BHK</h3>
                    <p class="text-slate-500 text-sm"><i class="fa-solid fa-location-dot text-red-500 mr-1"></i> Saket Block J, New Delhi</p>
                    <div class="flex justify-between text-xs text-slate-500 pt-3 border-t">
                        <span><i class="fa-solid fa-bed mr-1"></i> 2 Beds</span>
                        <span><i class="fa-solid fa-bath mr-1"></i> 2 Baths</span>
                        <span><i class="fa-solid fa-couch mr-1"></i> Furnished</span>
                    </div>
                </div>
            </div>

            <div class="bg-white rounded-xl shadow-md overflow-hidden border border-slate-100 hover:shadow-lg transition">
                <div class="relative">
                    <img src="https://images.unsplash.com/photo-1555854877-bab0e564b8d5?auto=format&fit=crop&w=600&q=80" alt="PG Room" class="w-full h-48 object-cover">
                    <span class="absolute top-3 left-3 bg-amber-600 text-white text-xs font-bold px-3 py-1 rounded-full uppercase">PG / Co-Living</span>
                </div>
                <div class="p-5 space-y-3">
                    <div class="text-xl font-bold text-slate-900">₹ 14,000 <span class="text-sm font-normal text-slate-500">/bed</span></div>
                    <h3 class="font-semibold text-slate-800 text-lg">Modern Girls/Boys Luxury PG</h3>
                    <p class="text-slate-500 text-sm"><i class="fa-solid fa-location-dot text-red-500 mr-1"></i> Hauz Khas (Near Metro)</p>
                    <div class="flex justify-between text-xs text-slate-500 pt-3 border-t">
                        <span><i class="fa-solid fa-utensils mr-1"></i> Meals Included</span>
                        <span><i class="fa-solid fa-wifi mr-1"></i> High Speed Wi-Fi</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="list-property" class="bg-slate-100 py-16">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-white rounded-2xl shadow-xl p-8 md:p-10 border border-slate-200">
                <div class="text-center mb-8">
                    <h2 class="text-3xl font-bold text-slate-900">List Your Property or PG</h2>
                    <p class="text-slate-500 mt-2">Reach thousands of verified buyers, tenants, and students looking in South Delhi.</p>
                </div>

                <form class="space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">Full Name</label>
                            <input type="text" placeholder="John Doe" class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none text-sm border-slate-300">
                        </div>

                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">Phone Number</label>
                            <input type="tel" placeholder="+91 98765 43210" class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none text-sm border-slate-300">
                        </div>

                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">Listing Type</label>
                            <select class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none text-sm border-slate-300 bg-white">
                                <option value="sell">Sell Property</option>
                                <option value="rent">Rent Property</option>
                                <option value="pg">PG / Hostel Accommodation</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">South Delhi Area</label>
                            <select class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none text-sm border-slate-300 bg-white">
                                <option value="gk">Greater Kailash</option>
                                <option value="saket">Saket</option>
                                <option value="hauz-khas">Hauz Khas</option>
                                <option value="malviya-nagar">Malviya Nagar</option>
                                <option value="green-park">Green Park</option>
                                <option value="lajpat-nagar">Lajpat Nagar</option>
                                <option value="other">Other South Delhi Location</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">Expected Price / Monthly Rent (₹)</label>
                            <input type="number" placeholder="e.g., 25000" class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none text-sm border-slate-300">
                        </div>

                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">I am an</label>
                            <div class="flex items-center space-x-4 mt-3 text-sm text-slate-600">
                                <label class="flex items-center cursor-pointer">
                                    <input type="radio" name="user_type" value="owner" class="mr-2 text-indigo-600 focus:ring-indigo-500" checked> Owner
                                </label>
                                <label class="flex items-center cursor-pointer">
                                    <input type="radio" name="user_type" value="agent" class="mr-2 text-indigo-600 focus:ring-indigo-500"> Agent / Broker
                                </label>
                            </div>
                        </div>
                    </div>

                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-2">Property Details & Amenities</label>
                        <textarea rows="4" placeholder="Mention BHK config, floor number, furnishing status, amenities, PG rules, etc." class="w-full p-3 border rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none text-sm border-slate-300"></textarea>
                    </div>

                    <button type="submit" class="w-full bg-slate-900 hover:bg-slate-800 text-white font-bold py-3.5 rounded-lg shadow-md transition">
                        Submit Listing for Verification
                    </button>
                </form>
            </div>
        </div>
    </section>

    <footer class="bg-slate-900 text-slate-400 py-10">
        <div class="max-w-7xl mx-auto px-4 text-center space-y-4">
            <p class="text-white font-bold text-lg">SouthDelhiHomes</p>
            <p class="text-xs">Connecting buyers, renters, and PG seekers directly across South Delhi.</p>
            <p class="text-xs pt-4 border-t border-slate-800">&copy; 2026 SouthDelhiHomes. All rights reserved.</p>
        </div>
    </footer>

</body>
</html>
