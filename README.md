# Hesap-makinası

print("===== HESAP MAKİNESİ =====")

sayi1 = float(input("Birinci sayıyı gir: "))
islem = input("İşlem seç (+, -, *, /): ")
sayi2 = float(input("İkinci sayıyı gir: "))

if islem == "+":
    sonuc = sayi1 + sayi2

elif islem == "-":
    sonuc = sayi1 - sayi2

elif islem == "*":
    sonuc = sayi1 * sayi2

elif islem == "/":
    if sayi2 != 0:
        sonuc = sayi1 / sayi2
    else:
        sonuc = "Sıfıra bölme yapılamaz!"

else:
    sonuc = "Geçersiz işlem!"

print("Sonuç:", sonuc)

