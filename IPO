# PROGRAM ANALISIS KEPRIBADIAN DAN PREDIKSI MBTI
# ==============================================

import datetime

# Data referensi MBTI berdasarkan preferensi
MBTI_TYPES = {
    "ISTJ": {"nama": "The Inspector", "deskripsi": "Bertanggung jawab, praktis, terorganisir"},
    "ISFJ": {"nama": "The Protector", "deskripsi": "Hangat, penuh perhatian, setia"},
    "INFJ": {"nama": "The Counselor", "deskripsi": "Visioner, empatik, idealis"},
    "INTJ": {"nama": "The Mastermind", "deskripsi": "Strategis, independen, analitis"},
    "ISTP": {"nama": "The Craftsman", "deskripsi":"Logis, praktis, spontan"},
    "ISFP": {"nama": "The Composer", "deskripsi": "Sensitif, artistik, penuh kasih"},
    "INFP": {"nama": "The Healer", "deskripsi": "Idealis, kreatif, empatik"},
    "INTP": {"nama": "The Architect", "deskripsi": "Inovatif, intelektual, logis"},
    "ESTP": {"nama": "The Dynamo", "deskripsi": "Energik, pragmatis, berani"},
    "ESFP": {"nama": "The Performer", "deskripsi": "Spontan, ceria, sosial"},
    "ENFP": {"nama": "The Champion", "deskripsi": "Antusias, kreatif, optimis"},
    "ENTP": {"nama": "The Visionary", "deskripsi": "Cerdas, ingin tahu, inovatif"},
    "ESTJ": {"nama": "The Supervisor", "deskripsi": "Praktis, tegas, terorganisir"},
    "ESFJ": {"nama": "The Provider", "deskripsi": "Hangat, sosial, bertanggung jawab"},
    "ENFJ": {"nama": "The Teacher", "deskripsi": "Karismatik, inspiratif, empatik"},
    "ENTJ": {"nama": "The Commander", "deskripsi": "Pemimpin, strategis, tegas"}
}

# Data zodiak dan karakteristik
ZODIAC_TRAITS = {
    "Aries": {"element": "Api", "quality": "Kardinal", "traits": ["berani", "energik", "spontan"]},
    "Taurus": {"element": "Tanah", "quality": "Tetap", "traits": ["stabil", "sabar", "materialistis"]},
    "Gemini": {"element": "Udara", "quality": "Berubah", "traits": ["komunikatif", "cerdas", "adaptif"]},
    "Cancer": {"element": "Air", "quality": "Kardinal", "traits": ["emosional", "protektif", "intuitif"]},
    "Leo": {"element": "Api", "quality": "Tetap", "traits": ["percaya diri", "kreatif", "dermawan"]},
    "Virgo": {"element": "Tanah", "quality": "Berubah", "traits": ["analitis", "praktis", "sistematis"]},
    "Libra": {"element": "Udara", "quality": "Kardinal", "traits": ["sosial", "adil", "estetis"]},
    "Scorpio": {"element": "Air", "quality": "Tetap", "traits": ["intens", "misterius", "berdaya"]},
    "Sagittarius": {"element": "Api", "quality": "Berubah", "traits": ["optimis", "petualang", "filosofis"]},
    "Capricorn": {"element": "Tanah", "quality": "Kardinal", "traits": ["ambisius", "disiplin", "tradisional"]},
    "Aquarius": {"element": "Udara", "quality": "Tetap", "traits": ["inovatif", "humanis", "independen"]},
    "Pisces": {"element": "Air", "quality": "Berubah", "traits": ["empatik", "artistik", "intuitif"]}
}

def get_zodiac(tanggal, bulan):
    """Menentukan zodiak berdasarkan tanggal dan bulan lahir"""
    if (bulan == 3 and tanggal >= 21) or (bulan == 4 and tanggal <= 19):
        return "Aries"
    elif (bulan == 4 and tanggal >= 20) or (bulan == 5 and tanggal <= 20):
        return "Taurus"
    elif (bulan == 5 and tanggal >= 21) or (bulan == 6 and tanggal <= 20):
        return "Gemini"
    elif (bulan == 6 and tanggal >= 21) or (bulan == 7 and tanggal <= 22):
        return "Cancer"
    elif (bulan == 7 and tanggal >= 23) or (bulan == 8 and tanggal <= 22):
        return "Leo"
    elif (bulan == 8 and tanggal >= 23) or (bulan == 9 and tanggal <= 22):
        return "Virgo"
    elif (bulan == 9 and tanggal >= 23) or (bulan == 10 and tanggal <= 22):
        return "Libra"
    elif (bulan == 10 and tanggal >= 23) or (bulan == 11 and tanggal <= 21):
        return "Scorpio"
    elif (bulan == 11 and tanggal >= 22) or (bulan == 12 and tanggal <= 21):
        return "Sagittarius"
    elif (bulan == 12 and tanggal >= 22) or (bulan == 1 and tanggal <= 19):
        return "Capricorn"
    elif (bulan == 1 and tanggal >= 20) or (bulan == 2 and tanggal <= 18):
        return "Aquarius"
    else:
        return "Pisces"

def predict_mbti(zodiak, hobi, umur):
    """Memprediksi MBTI berdasarkan zodiak, hobi, dan umur"""
    # Analisis berdasarkan zodiak
    zodiac_data = ZODIAC_TRAITS.get(zodiak, {})
    element = zodiac_data.get("element", "")
    traits = zodiac_data.get("traits", [])
    
    # Inisialisasi skor untuk setiap dimensi MBTI
    scores = {
        "E": 0, "I": 0,  # Extraversion vs Introversion
        "S": 0, "N": 0,  # Sensing vs Intuition
        "T": 0, "F": 0,  # Thinking vs Feeling
        "J": 0, "P": 0   # Judging vs Perceiving
    }
    
    # Analisis berdasarkan elemen zodiak
    if element == "Api":
        scores["E"] += 2  # Aries, Leo, Sagittarius cenderung ekstrover
        scores["N"] += 1  # Visioner
        scores["P"] += 1  # Spontan
    elif element == "Tanah":
        scores["I"] += 1  # Taurus, Virgo, Capricorn cenderung introver
        scores["S"] += 2  # Praktis
        scores["J"] += 2  # Terstruktur
    elif element == "Udara":
        scores["E"] += 2  # Gemini, Libra, Aquarius sosial
        scores["N"] += 1  # Konseptual
        scores["P"] += 1  # Fleksibel
    elif element == "Air":
        scores["I"] += 1  # Cancer, Scorpio, Pisces introspektif
        scores["F"] += 2  # Emosional
        scores["N"] += 1  # Intuitif
    
    # Analisis berdasarkan sifat zodiak
    for trait in traits:
        if trait in ["berani", "energik", "sosial", "percaya diri"]:
            scores["E"] += 1
        if trait in ["stabil", "sabar", "analitis", "praktis"]:
            scores["S"] += 1
        if trait in ["emosional", "empatik", "intuitif", "artistik"]:
            scores["F"] += 1
        if trait in ["disiplin", "terorganisir", "tradisional", "sistematis"]:
            scores["J"] += 1
        if trait in ["spontan", "adaptif", "petualang", "fleksibel"]:
            scores["P"] += 1
    
    # Analisis berdasarkan hobi
    hobi_lower = hobi.lower()
    if any(word in hobi_lower for word in ["olahraga", "bersosialisasi", "party", "nongkrong"]):
        scores["E"] += 2
    if any(word in hobi_lower for word in ["membaca", "menulis", "gaming", "programming"]):
        scores["I"] += 2
    if any(word in hobi_lower for word in ["seni", "musik", "menari", "fotografi"]):
        scores["F"] += 1
        scores["N"] += 1
    if any(word in hobi_lower for word in ["sains", "matematika", "logika", "teknologi"]):
        scores["T"] += 2
        scores["S"] += 1
    if any(word in hobi_lower for word in ["memasak", "berkebun", "kerajinan", "DIY"]):
        scores["S"] += 1
        scores["J"] += 1
    if any(word in hobi_lower for word in ["traveling", "petualangan", "eksplorasi"]):
        scores["P"] += 2
        scores["N"] += 1
    
    # Analisis berdasarkan umur
    if umur < 20:
        scores["P"] += 1  # Muda lebih fleksibel
    elif umur > 40:
        scores["J"] += 1  # Dewasa lebih terstruktur
    
    # Tentukan tipe MBTI
    mbti_type = ""
    
    # Extraversion (E) vs Introversion (I)
    if scores["E"] > scores["I"]:
        mbti_type += "E"
    else:
        mbti_type += "I"
    
    # Sensing (S) vs Intuition (N)
    if scores["S"] > scores["N"]:
        mbti_type += "S"
    else:
        mbti_type += "N"
    
    # Thinking (T) vs Feeling (F)
    if scores["T"] > scores["F"]:
        mbti_type += "T"
    else:
        mbti_type += "F"
    
    # Judging (J) vs Perceiving (P)
    if scores["J"] > scores["P"]:
        mbti_type += "J"
    else:
        mbti_type += "P"
    
    return mbti_type

# 1. INPUT DATA
print("=" * 60)
print("PROGRAM ANALISIS KEPRIBADIAN DAN PREDIKSI MBTI".center(60))
print("=" * 60)

# Input data pribadi
nama = input("\n👤 Masukkan nama lengkap Anda: ").strip()
umur = int(input("🎂 Masukkan umur Anda: "))

# Input tanggal lahir untuk zodiak
print("\n📅 Masukkan tanggal lahir Anda:")
tanggal_lahir = int(input("   Tanggal (1-31): "))
bulan_lahir = int(input("   Bulan (1-12): "))

# Input hobi
hobi = input("\n🎯 Sebutkan hobi utama Anda (contoh: membaca, olahraga, musik): ").strip()

# 2. PROSES ANALISIS
print("\n" + "=" * 60)
print("ANALISIS DATA...".center(60))
print("=" * 60)

# Tentukan zodiak
zodiak = get_zodiac(tanggal_lahir, bulan_lahir)
zodiac_data = ZODIAC_TRAITS.get(zodiak, {})

# Prediksi MBTI
mbti_prediksi = predict_mbti(zodiak, hobi, umur)
mbti_data = MBTI_TYPES.get(mbti_prediksi, {})

# 3. OUTPUT HASIL
print("\n" + "✨" * 30)
print("HASIL ANALISIS KEPRIBADIAN".center(60))
print("✨" * 30)

print(f"\n👤 PROFIL INDIVIDU:")
print(f"   Nama          : {nama}")
print(f"   Umur          : {umur} tahun")
print(f"   Tanggal Lahir : {tanggal_lahir}/{bulan_lahir}")
print(f"   Hobi          : {hobi}")

print(f"\n💫 ANALISIS ZODIAK:")
print(f"   Zodiak        : {zodiak}")
print(f"   Elemen        : {zodiac_data.get('element', 'Tidak diketahui')}")
print(f"   Kualitas      : {zodiac_data.get('quality', 'Tidak diketahui')}")
print(f"   Karakteristik : {', '.join(zodiac_data.get('traits', []))}")

print(f"\n🧠 PREDIKSI MBTI:")
print(f"   Tipe MBTI     : {mbti_prediksi}")
print(f"   Julukan       : {mbti_data.get('nama', 'Tidak diketahui')}")
print(f"   Deskripsi     : {mbti_data.get('deskripsi', 'Tidak diketahui')}")

# 4. INTERPRETASI MBTI DETAIL
print(f"\n📊 DIMENSI KEPRIBADIAN MBTI:")

# Extraversion vs Introversion
if mbti_prediksi[0] == "E":
    print(f"   • Extraversion (E): Energi dari interaksi sosial")
else:
    print(f"   • Introversion (I): Energi dari waktu sendiri")

# Sensing vs Intuition
if mbti_prediksi[1] == "S":
    print(f"   • Sensing (S): Fokus pada fakta dan detail konkret")
else:
    print(f"   • Intuition (N): Fokus pada pola dan kemungkinan")

# Thinking vs Feeling
if mbti_prediksi[2] == "T":
    print(f"   • Thinking (T): Pengambilan keputusan berdasarkan logika")
else:
    print(f"   • Feeling (F): Pengambilan keputusan berdasarkan nilai")

# Judging vs Perceiving
if mbti_prediksi[3] == "J":
    print(f"   • Judging (J): Terstruktur, terencana, menentukan")
else:
    print(f"   • Perceiving (P): Fleksibel, spontan, menyesuaikan")

# 5. ANALISIS KESESUAIAN ZODIAK DENGAN MBTI
print(f"\n🔍 ANALISIS KESESUAIAN:")

# Analisis kecocokan berdasarkan elemen zodiak
element = zodiac_data.get("element", "")
mbti_letter = mbti_prediksi[0]  # E atau I

if (element == "Api" and mbti_letter == "E") or (element == "Tanah" and mbti_letter == "I"):
    print(f"   • Zodiak {zodiak} ({element}) selaras dengan preferensi {mbti_letter}")
elif (element == "Udara" and mbti_letter == "E") or (element == "Air" and mbti_letter == "I"):
    print(f"   • Zodiak {zodiak} ({element}) selaras dengan preferensi {mbti_letter}")
else:
    print(f"   • Kombinasi unik: {zodiak} ({element}) dengan {mbti_prediksi}")

# 6. PROFESI YANG COCOK BERDASARKAN MBTI
print(f"\n💼 PROFESI YANG MUNGKIN COCOK:")

profesi_rekomendasi = {
    "ISTJ": ["Akuntan", "Manajer", "Hakim", "Programmer"],
    "ISFJ": ["Perawat", "Guru", "Pustakawan", "Admin"],
    "INFJ": ["Psikolog", "Konselor", "Penulis", "Aktivis"],
    "INTJ": ["Ilmuwan", "CEO", "Arsitek", "Strategist"],
    "ISTP": ["Teknisi", "Pilot", "Atlet", "Analis"],
    "ISFP": ["Seniman", "Desainer", "Musisi", "Fisioterapis"],
    "INFP": ["Penulis", "Psikolog", "Fotografer", "Konselor"],
    "INTP": ["Peneliti", "Programmer", "Filsuf", "Profesor"],
    "ESTP": ["Entrepreneur", "Marketing", "Atlet", "Sales"],
    "ESFP": ["Entertainer", "MC", "Event Planner", "Tour Guide"],
    "ENFP": ["Jurnalis", "Konsultan", "HRD", "Public Relations"],
    "ENTP": ["Pengacara", "Entrepreneur", "Inventor", "Konsultan"],
    "ESTJ": ["Manajer", "Polisi", "Hakim", "Administrator"],
    "ESFJ": ["Guru", "Perawat", "HRD", "Customer Service"],
    "ENFJ": ["Guru", "Konselor", "Politikus", "Manajer"],
    "ENTJ": ["CEO", "Pengacara", "Manajer Proyek", "Konsultan"]
}

profesi = profesi_rekomendasi.get(mbti_prediksi, ["Beragam profesi"])
for i, p in enumerate(profesi[:4], 1):
    print(f"   {i}. {p}")

# 7. FAKTA MENARIK
print(f"\n🎲 FAKTA MENARIK:")
print(f"   • Sekitar 1.5% populasi dunia memiliki tipe {mbti_prediksi}")
print(f"   • Kombinasi {zodiak} dan {mbti_prediksi} cukup unik")
print(f"   • Hobi {hobi} menunjukkan kecenderungan kreatif/praktis")

# 8. SARAN PENGEMBANGAN DIRI
print(f"\n🌟 SARAN PENGEMBANGAN DIRI:")
if mbti_prediksi[0] == "I":
    print(f"   • Cobalah lebih sering berinteraksi sosial untuk keseimbangan")
if mbti_prediksi[3] == "J":
    print(f"   • Beri ruang untuk spontanitas dan fleksibilitas")
else:
    print(f"   • Coba buat perencanaan yang lebih terstruktur")

print(f"\n" + "=" * 60)
print(f"Terima kasih {nama.split()[0]}! Kenali dirimu, berkembanglah! 🌈".center(60))
print("=" * 60)

# 9. OPSIONAL: SIMPAN HASIL ANALISIS
simpan = input("\n💾 Simpan hasil analisis? (y/n): ").lower()
if simpan == 'y':
    nama_file = f"profil_mbti_{nama.lower().replace(' ', '_')}.txt"
    with open(nama_file, 'w', encoding='utf-8') as f:
        f.write(f"ANALISIS KEPRIBADIAN - {nama}\n")
        f.write("=" * 40 + "\n")
        f.write(f"Tanggal: {datetime.datetime.now().strftime('%d/%m/%Y')}\n")
        f.write(f"Umur: {umur} tahun\n")
        f.write(f"Hobi: {hobi}\n")
        f.write(f"Zodiak: {zodiak}\n")
        f.write(f"Prediksi MBTI: {mbti_prediksi}\n")
        f.write(f"Deskripsi: {mbti_data.get('deskripsi', '')}\n")
        f.write(f"Profesi Rekomendasi: {', '.join(profesi)}\n")
    print(f"✅ Hasil disimpan di {nama_file}")
