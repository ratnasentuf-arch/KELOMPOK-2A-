# Aplikasi Pengelola BOM UMKM Sagu (Composite Pattern) - Kelompok 2A

Java 17+, Maven (opsional). Paket `bom`.

## Menjalankan tanpa Maven
    mkdir out
    javac -d out src/main/java/bom/*.java        # Windows PowerShell: javac -d out (Get-ChildItem src/main/java/bom/*.java)
    java -cp out bom.DemoBOM                      # demo non-interaktif
    java -cp out bom.AplikasiKonsol               # menu interaktif
    java -cp out bom.AplikasiGUI                  # GUI Swing (JTree)

## Pengujian (JUnit 5, 17 kasus)
    mvn test

## Struktur
- Component: KomponenProduk | Leaf: Daun, BahanBaku, TahapKerja, Kemasan
- Composite: Rakitan, ProdukJadi | Registry Leaf: PembuatLeaf, PabrikKomponen
- Persistensi: PenyimpanBOM | Klien: AplikasiKonsol, AplikasiGUI, DemoBOM
