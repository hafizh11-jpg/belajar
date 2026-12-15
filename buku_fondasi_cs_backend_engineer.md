# Fondasi Pemrograman dan Computer Science untuk Backend Engineer (Edisi 2026/2027+)

**Fokus Materi:** Struktur Data dan Algoritma (Complexity, Hashing, Tree, Graph, Queue)

## Kata Pengantar

Di era pengembangan perangkat lunak tahun 2026, 2027, dan tahun-tahun mendatang, asisten pemrograman berbasis AI mampu menghasilkan kode CRUD, konfigurasi API, hingga skrip deployment dalam hitungan detik. Namun, kemampuan menulis sintaks saja tidak lagi menjadi pembeda utama seorang Backend Engineer. Nilai seorang engineer justru terletak pada kemampuannya merancang sistem yang efisien, hemat biaya infrastruktur cloud, tahan terhadap lonjakan trafik, dan mudah dirawat.

Banyak masalah performa di sistem produksi—seperti query database yang melambat saat data menembus jutaan baris, server yang kehabisan memori akibat kebocoran struktur data, atau antrean proses yang macet saat terjadi lonjakan permintaan—berakar dari pemahaman yang lemah terhadap fondasi Ilmu Komputer (Computer Science).

Buku pembelajaran ini disusun khusus bagi pemula yang ingin membangun fondasi Backend Engineering yang kokoh. Setiap bab menggunakan pendekatan dua lapis:
1. **Analogi Sehari-hari:** Membangun intuisi cara kerja konsep tanpa istilah yang mengintimidasi.
2. **Penjelasan Teknis & Konteks Backend Modern:** Menghubungkan teori struktur data dan algoritma langsung ke arsitektur sistem nyata (database, caching, message broker, API, dan layanan berbasis AI).

Contoh kode dalam buku ini menggunakan bahasa **Python** karena sintaksnya bersih dan mudah dibaca oleh pemula, namun seluruh konsepnya berlaku universal untuk Go, Rust, Java, TypeScript, maupun C#.

## Daftar Isi

1. Bab 1: Complexity Analysis (Time dan Space Complexity)
2. Bab 2: Hashing (Hash Function, Hash Table, dan Distributed Caching)
3. Bab 3: Tree (Hierarki, Pencarian Cepat, dan Database Indexing)
4. Bab 4: Graph (Jaringan, Relasi Kompleks, dan Orkestrasi Sistem)
5. Bab 5: Queue (Antrean, Konkurensi, dan Arsitektur Event-Driven)
6. Bab 6: Studi Kasus Integrasi dan Panduan Memilih Struktur Data

## Bab 1: Complexity Analysis (Time dan Space Complexity)

### Mengapa Complexity Penting di Dunia Backend?

Bayangkan Anda menulis sebuah endpoint API yang berjalan sangat cepat saat diuji di laptop dengan 50 data pengguna. Dua bulan kemudian, aplikasi Anda memiliki 1 juta pengguna, dan endpoint tersebut tiba-tiba membuat server mengalami *timeout* serta tagihan CPU cloud melonjak tajam.

Masalahnya bukan pada kecepatan prosesor atau bahasa pemrograman yang Anda pakai, melainkan pada **kompleksitas algoritma**. Complexity analysis adalah cara objektif untuk mengukur seberapa cepat waktu eksekusi (**Time Complexity**) dan seberapa banyak memori yang dipakai (**Space Complexity**) oleh sebuah kode seiring bertambahnya ukuran data masukan ($n$).

### Analogi Sederhana: Mencari Nama di Buku Telepon

Bayangkan Anda mencari nama "Budi Santoso" di sebuah buku direktori berisi 10.000 nama:
* **Cara 1 (Linear):** Anda memeriksa halaman demi halaman dari awal hingga ketemu. Jika nama tersebut berada di halaman terakhir, Anda harus memeriksa 10.000 entri. Jika bukunya menebal jadi 1.000.000 nama, usaha Anda naik 100 kali lipat.
* **Cara 2 (Binary Search):** Karena buku sudah urut abjad, Anda membuka tepat di bagian tengah. Jika huruf "B" ada di sebelah kiri, Anda membuang separuh bagian kanan, lalu membelah sisanya lagi di tengah. Untuk 1.000.000 nama, Anda hanya butuh maksimal sekitar 20 kali buka halaman.

### Notasi Big-O ($O$)

Dalam Computer Science, kita menggunakan notasi **Big-O** untuk menggambarkan laju pertumbuhan kebutuhan waktu atau memori pada kondisi terburuk (*worst-case scenario*) saat ukuran data $n$ membesar.

| Notasi Big-O | Nama | Analogi Kecepatan | Contoh Kasus di Backend |
| :--- | :--- | :--- | :--- |
| $O(1)$ | Constant Time | Langsung ketemu tanpa mencari | Mengambil nilai dari Hash Map atau Redis berdasarkan key |
| $O(\log n)$ | Logarithmic Time | Membelah masalah menjadi dua setiap langkah | Pencarian pada B-Tree index di PostgreSQL atau Binary Search |
| $O(n)$ | Linear Time | Memeriksa seluruh item satu per satu | Melakukan *full table scan* di database tanpa index |
| $O(n \log n)$ | Linearithmic Time | Mengurutkan data secara efisien | Mengurutkan hasil query (`ORDER BY`) atau algoritma Merge Sort |
| $O(n^2)$ | Quadratic Time | Membandingkan setiap item dengan semua item lain | Loop bersarang (*nested loop*), mencocokkan dua daftar tanpa Hash Map |

#### Dampak Skala Data terhadap Waktu Eksekusi

Asumsikan 1 operasi memakan waktu 1 mikrodetik ($10^{-6}$ detik). Perhatikan perbedaan drastis saat data ($n$) mencapai 100.000 item:
* $O(1)$: 1 mikrodetik (instan).
* $O(\log n)$: sekitar 17 mikrodetik (instan).
* $O(n)$: 0,1 detik (masih terasa cepat).
* $O(n^2)$: $10^{10}$ operasi, atau sekitar **2,7 jam** (server dipastikan lumpuh).

### Best-Case, Average-Case, Worst-Case, dan Amortized

1. **Best-Case:** Kondisi paling beruntung (misalnya item yang dicari ada di indeks ke-0). Jarang dijadikan patokan merancang sistem.
2. **Average-Case:** Rata-rata performa pada input acak yang wajar.
3. **Worst-Case:** Kondisi paling buruk (misalnya data sama sekali tidak ada sehingga harus diperiksa sampai akhir). Backend engineer selalu merancang kapasitas berdasarkan worst-case agar sistem tidak tumbang saat diserang *edge case*.
4. **Amortized Complexity:** Rata-rata biaya per operasi dalam serangkaian panjang eksekusi. Contoh klasiknya adalah penambahan elemen (`append`) ke array dinamis (`list` di Python atau `slice` di Go). Biasanya operasi ini $O(1)$, namun sesekali saat kapasitas array penuh, sistem harus mengalokasikan memori baru berukuran dua kali lipat dan menyalin seluruh elemen lama ($O(n)$). Karena kejadian penyalinan ini semakin jarang terjadi seiring membesarnya array, biaya rata-ratanya tetap **$O(1)$ amortized**.

### Space Complexity (Kompleksitas Memori)

Space complexity mengukur memori tambahan yang dialokasikan oleh algoritma. Di lingkungan cloud-native 2026/2027+ (seperti Kubernetes pod dengan batas RAM ketat atau fungsi Serverless), boros memori bisa memicu **OOMKilled (Out of Memory)**.

Sering kali dalam rekayasa backend terjadi **Time-Space Trade-off**: kita sengaja menggunakan sedikit lebih banyak memori (misalnya menyimpan hasil komputasi di cache atau Hash Map) agar waktu eksekusi turun drastis dari $O(n^2)$ menjadi $O(n)$.

### Contoh Kode: Mengubah $O(n^2)$ Menjadi $O(n)$

Misalkan kita memiliki daftar ID pengguna yang aktif dan daftar ID transaksi, lalu ingin mencari transaksi mana saja yang berasal dari pengguna aktif.

```python
# PENDEKATAN LAMBAT: O(n * m) - Nested Loop
# Jika active_users = 50.000 dan transactions = 50.000, iterasi mencapai 2,5 miliar kali.
def filter_transaksi_lambat(active_users: list[int], transactions: list[dict]) -> list[dict]:
    hasil = []
    for tx in transactions:
        # Operator 'in' pada list melakukan pencarian linear O(n)
        if tx["user_id"] in active_users:
            hasil.append(tx)
    return hasil


# PENDEKATAN CEPAT: O(n + m) - Memanfaatkan Set (Hash Table)
# Waktu eksekusi turun dari hitungan menit menjadi milidetik.
# Konsekuensinya: butuh memori tambahan O(n) untuk menyimpan active_set.
def filter_transaksi_cepat(active_users: list[int], transactions: list[dict]) -> list[dict]:
    active_set = set(active_users)  # Pembuatan set memakan waktu O(n)
    hasil = []
    for tx in transactions:
        # Operator 'in' pada set memakan waktu O(1) rata-rata
        if tx["user_id"] in active_set:
            hasil.append(tx)
    return hasil
```

### Konteks Backend Modern (2026/2027+)

* **N+1 Query Problem:** Mengambil 100 data artikel (1 query), lalu melakukan loop di kode backend untuk mengambil nama penulis tiap artikel (100 query tambahan). Ini adalah bentuk kompleksitas jaringan $O(n)$ round-trip yang menghancurkan latensi API. Solusinya adalah melakukan `JOIN` atau `WHERE id IN (...)` untuk menurunkannya menjadi $O(1)$ atau $O(2)$ round-trip.
* **Pagination (`OFFSET` vs `Cursor`):** Query SQL `SELECT * FROM logs LIMIT 20 OFFSET 1000000` memiliki kompleksitas $O(n)$ karena database tetap harus membaca dan membuang 1 juta baris pertama. Gunakan *Cursor-based Pagination* (`WHERE id > last_seen_id LIMIT 20`) dengan index agar tetap $O(\log n)$.

### Latihan Mandiri Bab 1

1. Periksa sebuah fungsi yang berisi dua loop berurutan (bukan bersarang), masing-masing mengulang sebanyak $n$ kali. Berapa kompleksitas Big-O fungsi tersebut?
2. Jika Anda memanggil API eksternal di dalam sebuah loop untuk 500 user, mengapa hal tersebut lebih berbahaya daripada sekadar $O(n)$ di CPU lokal?

## Bab 2: Hashing (Hash Function, Hash Table, dan Konsistensi Data)

### Analogi Loker Penitipan Barang

Bayangkan sebuah pusat perbelanjaan dengan 1.000 loker. Jika barang ditaruh secara acak tanpa nomor, petugas harus membuka loker satu per satu untuk mencari tas Anda ($O(n)$).

Sekarang bayangkan ada aturan matematis sederhana: ambil 3 angka terakhir nomor KTP Anda, lalu taruh tas di loker dengan nomor tersebut. Saat Anda kembali, petugas tidak perlu mencari dari loker pertama; ia cukup memasukkan nomor KTP Anda ke rumus tersebut dan langsung menuju loker yang tepat dalam satu langkah ($O(1)$). Rumus itu disebut **Hash Function**, dan deretan lokernya adalah **Hash Table**.

### Cara Kerja Hash Function dan Hash Table

1. **Key:** Data unik yang ingin disimpan atau dicari (misalnya `"user_42"` atau `"email@contoh.com"`).
2. **Hash Function:** Fungsi deterministik yang mengubah key dengan panjang bervariasi menjadi angka bulat dengan ukuran tetap (disebut *hash code* atau *digest*). Sifat mutlaknya: input yang sama **selalu** menghasilkan output yang sama.
3. **Bucket / Array Index:** Hasil hash dimodulo (`hash_code % ukuran_array`) agar dipetakan ke indeks array di memori.

Di bahasa pemrograman modern, struktur data ini hadir sebagai `dict` / `set` (Python), `map` (Go), `HashMap` (Java/Rust), atau `Map` / `Object` (JavaScript/TypeScript).

### Masalah Klasik: Hash Collision dan Penanganannya

Karena jumlah kemungkinan key tidak terbatas (berbagai macam string) sedangkan kapasitas array di memori terbatas, dua key yang berbeda bisa saja menghasilkan indeks bucket yang sama. Peristiwa ini disebut **Hash Collision**.

Ada dua strategi utama menanganinya:
1. **Separate Chaining:** Setiap bucket menyimpan pointer ke sebuah Linked List (atau struktur pohon kecil jika panjang). Jika dua key mendarat di indeks yang sama, keduanya ditaruh dalam rantai di indeks tersebut.
2. **Open Addressing (Probing):** Jika indeks yang dituju sudah terisi, sistem mencari slot kosong berikutnya di array berdasarkan pola tertentu (misalnya geser +1 slot ke kanan pada *Linear Probing*).

### Load Factor dan Rehashing

**Load Factor** adalah rasio antara jumlah item yang tersimpan dengan total kapasitas bucket:

$$\text{Load Factor} = \frac{\text{Jumlah Item}}{\text{Kapasitas Bucket}}$$

Jika Hash Table terlalu penuh (misalnya Load Factor > 0,75), risiko collision meningkat drastis dan kecepatan lookup merosot dari $O(1)$ menuju $O(n)$. Untuk mencegahnya, Hash Table melakukan **Rehashing**: mengalokasikan array baru yang jauh lebih besar (biasanya 2x lipat) dan menghitung ulang posisi semua item ke array baru tersebut.

Catatan penting untuk pemula: saat backend memproses jutaan objek sekaligus ke dalam sebuah dictionary, proses rehashing sesekali dapat menyebabkan lonjakan penggunaan CPU dan RAM sementara (*latency spike*).

### Hashing di Dunia Backend Modern (2026/2027+)

#### 1. Caching dan Session Store (Redis / Valkey)
Menyimpan data profil pengguna atau hasil query database yang sering diakses ke dalam key-value store berbasis memori memberikan akses $O(1)$. Di balik layar, engine cache mengandalkan hash table yang dioptimalkan.

#### 2. Keamanan Password (Cryptographic Hash)
Tidak semua hash function diciptakan sama:
* **Non-cryptographic Hash (MurmurHash, xxHash):** Sangat cepat, dipakai untuk Hash Table, sharding, dan checksum data. Tidak aman untuk password.
* **Cryptographic Hash (SHA-256):** Sulit dibalik (*one-way*), dipakai untuk integritas file dan tanda tangan digital (JWT/HMAC). Namun tetap terlalu cepat sehingga rentan *brute-force* GPU jika dipakai langsung untuk password.
* **Password Hashing (Argon2id, bcrypt):** Sengaja dibuat lambat dan memakan memori agar penyerang tidak bisa menebak jutaan kombinasi password per detik.

#### 3. Consistent Hashing untuk Distributed System
Jika Anda memiliki 3 server cache (Server A, B, C) dan menggunakan rumus sederhana `hash(key) % 3`, apa yang terjadi jika Server C mati atau Anda menambah Server D? Rumusnya berubah menjadi `% 4`, sehingga hampir seluruh key berpindah server dan memicu *cache miss* massal yang bisa menjatuhkan database utama.

**Consistent Hashing** memetakan baik server maupun key ke sebuah lingkaran maya (*hash ring* $0$ hingga $2^{32}-1$). Saat satu server ditambah atau dihapus, hanya sebagian kecil key ($1/k$, di mana $k$ adalah jumlah server) yang perlu dipindahkan. Konsep ini adalah tulang punggung database terdistribusi dan load balancer modern.

#### 4. Bloom Filter (Bonus Praktis)
Struktur data probabilistik berbasis beberapa hash function. Digunakan untuk menjawab "Apakah username ini **pasti belum** dipakai?" atau "Apakah data ini ada di disk?" dengan memori yang sangat kecil. Bloom filter bisa memberi tahu bahwa data *pasti tidak ada* (0% false negative), atau *mungkin ada* (persentase kecil false positive), sehingga menghemat jutaan query database yang tidak perlu.

### Contoh Kode: Implementasi Rate Limiter Sederhana & Deduplikasi

```python
import time

class SimpleRateLimiter:
    """
    Membatasi maksimal N request per user dalam jendela waktu tertentu
    menggunakan Hash Table (dict). Kompleksitas cek per request: O(1).
    """
    def __init__(self, max_requests: int, window_seconds: int):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        # Key: user_id (str), Value: dict berisi count dan window_start
        self.storage: dict[str, dict] = {}

    def allow_request(self, user_id: str) -> bool:
        now = time.time()
        record = self.storage.get(user_id)

        if record is None or (now - record["window_start"] >= self.window_seconds):
            # Buat window baru jika belum ada atau sudah kedaluwarsa
            self.storage[user_id] = {"count": 1, "window_start": now}
            return True

        if record["count"] < self.max_requests:
            record["count"] += 1
            return True

        return False


# Simulasi pemakaian
limiter = SimpleRateLimiter(max_requests=3, window_seconds=10)
for i in range(1, 5):
    diizinkan = limiter.allow_request("user_101")
    print(f"Request ke-{i}: {'Diizinkan' if diizinkan else 'Ditolak (429 Too Many Requests)'}")
```

### Latihan Mandiri Bab 2

1. Mengapa tipe data `list` di Python tidak bisa dijadikan key di dalam `dict` (unhashable), sedangkan `tuple` yang berisi angka bisa?
2. Jelaskan mengapa menyimpan password pengguna menggunakan `SHA-256` saja tanpa *salt* dan algoritma seperti `Argon2id` merupakan celah keamanan.

## Bab 3: Tree (Hierarki, Pencarian Cepat, dan Database Indexing)

### Analogi Silsilah Keluarga dan Struktur Folder

Struktur data seperti array dan hash table bersifat datar (*flat*). Namun, banyak data di dunia nyata bersifat hierarkis—seperti struktur folder di komputer Anda (`root/home/user/dokumen`), kategori produk e-commerce, atau struktur organisasi perusahaan.

Dalam Computer Science, hierarki ini dimodelkan dengan **Tree**:
* **Root:** Node paling atas yang tidak memiliki induk (*parent*).
* **Parent & Child:** Node yang terhubung ke bawah; satu parent bisa memiliki banyak child, tetapi dalam Tree standar setiap child hanya punya satu parent.
* **Edge:** Garis penghubung antara parent dan child.
* **Leaf:** Node paling bawah yang tidak memiliki child sama sekali.
* **Height / Depth:** Tinggi pohon dari root ke leaf terjauh.

### Binary Tree dan Binary Search Tree (BST)

**Binary Tree** adalah tree di mana setiap node maksimal memiliki 2 child (kiri dan kanan).
**Binary Search Tree (BST)** menambahkan aturan urutan yang sangat berguna:
* Semua nilai di cabang **kiri** selalu **lebih kecil** dari nilai node saat ini.
* Semua nilai di cabang **kanan** selalu **lebih besar** dari nilai node saat ini.

Dengan aturan ini, mencari angka pada BST yang seimbang memakan waktu **$O(\log n)$**, karena setiap langkah langsung membuang separuh cabang yang tidak relevan.

#### Jebakan Skewed Tree
Jika Anda memasukkan data yang sudah terurut (`1, 2, 3, 4, 5`) ke dalam BST biasa tanpa penyeimbangan, semua angka akan masuk ke cabang kanan terus-menerus. Tree berubah bentuk menjadi garis lurus (mirip Linked List), dan performa pencariannya jatuh menjadi **$O(n)$**.

Solusinya adalah **Self-Balancing BST** seperti **AVL Tree** atau **Red-Black Tree**, yang otomatis melakukan rotasi node setiap kali tinggi cabang kiri dan kanan mulai timpang.

### Tree Spesialis di Dunia Backend (2026/2027+)

#### 1. B-Tree dan B+ Tree (Jantung Database Relasional)
Database seperti PostgreSQL, MySQL (InnoDB), dan SQLite tidak menggunakan BST biasa untuk menyimpan index, melainkan **B+ Tree**. Mengapa?
* BST hanya menyimpan 1 kunci per node dan memiliki cabang sangat dalam. Membaca node dari disk (SSD/NVMe) jauh lebih lambat daripada membaca RAM.
* **B+ Tree** memiliki node yang lebar (satu node bisa menampung ratusan kunci sekaligus sesuai ukuran *page* disk, misalnya 8 KB atau 16 KB), sehingga tinggi pohon sangat dangkal. Untuk 100 juta baris data, B+ Tree sering kali hanya memiliki tinggi 3 atau 4 tingkat!
* Semua data atau pointer data disimpan di level *leaf* yang saling terhubung secara berurutan, sehingga query rentang (`WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31'`) menjadi sangat cepat.

#### 2. LSM-Tree (Log-Structured Merge-Tree)
Digunakan oleh database modern berorientasi tulis tinggi (*write-heavy*) seperti RocksDB, Cassandra, ScyllaDB, dan banyak storage engine terdistribusi. Alih-alih mengubah data di tengah-tengah B-Tree di disk, LSM-Tree menulis data baru secara berurutan (*append-only*) ke memori (*MemTable*) lalu menggabungkannya (*compaction*) ke disk secara bertahap.

#### 3. Trie (Prefix Tree)
Struktur tree khusus untuk menyimpan string berdasarkan karakter demi karakter.
* **Kegunaan:** Fitur *autocomplete* pencarian, pengecekan ejaan, dan **URL Routing** pada web framework (mencocokkan path seperti `/api/v1/users/:id` dengan cepat). Kompleksitas pencariannya hanya bergantung pada panjang kata ($O(L)$), bukan jumlah total kata yang tersimpan.

#### 4. Heap (Min-Heap / Max-Heap)
Binary tree khusus di mana pada **Min-Heap**, nilai parent selalu lebih kecil atau sama dengan anak-anaknya (elemen terkecil selalu berada di Root).
* Mengambil elemen terkecil memakan waktu $O(1)$.
* Menambah atau menghapus elemen memakan waktu $O(\log n)$.
* Sangat efisien untuk mencari "Top-K" elemen (misalnya 10 produk terlaris dari jutaan transaksi) tanpa harus mengurutkan seluruh data ($O(n \log n)$).

### Cara Menjelajahi Tree (Traversal)

Ada dua pendekatan utama:
1. **DFS (Depth-First Search):** Menelusuri satu cabang sampai ke ujung paling bawah sebelum berpindah ke cabang lain. Biasanya diimplementasikan dengan rekursi atau Stack. Terdiri dari *Preorder*, *Inorder* (pada BST menghasilkan data terurut!), dan *Postorder*.
2. **BFS (Breadth-First Search / Level-Order):** Menelusuri pohon tingkat demi tingkat dari atas ke bawah. Diimplementasikan menggunakan **Queue**.

### Contoh Kode: Trie untuk Autocomplete Endpoint

```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, "TrieNode"] = {}
        self.is_end_of_word: bool = False


class AutocompleteTrie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for char in word.lower():
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end_of_word = True

    def search_prefix(self, prefix: str) -> list[str]:
        node = self.root
        prefix = prefix.lower()
        # 1. Jalan menyusuri trie sesuai huruf pada prefix: O(len(prefix))
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]

        # 2. Kumpulkan semua kata di bawah node prefix menggunakan DFS
        results = []
        self._dfs(node, prefix, results)
        return results

    def _dfs(self, node: TrieNode, current_word: str, results: list[str]) -> None:
        if node.is_end_of_word:
            results.append(current_word)
        for char, child_node in node.children.items():
            self._dfs(child_node, current_word + char, results)


# Simulasi pemakaian
trie = AutocompleteTrie()
for kata in ["backend", "backup", "balancer", "database", "dataflow"]:
    trie.insert(kata)

print(trie.search_prefix("ba"))   # Output: ['backend', 'backup', 'balancer']
print(trie.search_prefix("dat"))  # Output: ['database', 'dataflow']
```

### Latihan Mandiri Bab 3

1. Mengapa menjalankan query `WHERE email LIKE '%@gmail.com'` (diawali tanda `%`) di SQL tidak bisa memanfaatkan index B+ Tree secara optimal dibandingkan `WHERE email LIKE 'budi%'`?
2. Jika Anda ingin mencari 5 server dengan penggunaan CPU paling rendah dari 1.000 server secara terus-menerus, struktur data berbasis tree apa yang paling cocok?

## Bab 4: Graph (Jaringan, Relasi Kompleks, dan Sistem Terdistribusi)

### Analogi Peta Jalan dan Jaringan Pertemanan

Tree memiliki aturan ketat: setiap node hanya boleh punya satu induk dan tidak boleh ada jalur memutar (*cycle*). Namun, banyak masalah nyata jauh lebih bebas daripada itu. Di peta jalan, Anda bisa pergi dari Kota A ke Kota B lewat beberapa rute berbeda dan berputar kembali ke Kota A. Di media sosial, Anda bisa berteman dengan teman dari teman Anda.

Struktur data untuk memodelkan hubungan bebas seperti ini disebut **Graph**.

### Terminologi Dasar Graph

* **Vertex (Node):** Titik atau entitas (contoh: pengguna, kota, layanan microservice, atau dokumen).
* **Edge:** Garis penghubung antar dua vertex (contoh: relasi pertemanan, jalan raya, atau panggilan API antar service).
* **Directed vs Undirected:**
  * *Undirected:* Hubungan dua arah (contoh: berteman di Facebook, A terhubung ke B dan B terhubung ke A).
  * *Directed:* Hubungan satu arah (contoh: *follow* di X/Instagram, atau Service A memanggil Service B).
* **Weighted vs Unweighted:**
  * *Weighted:* Setiap edge memiliki nilai/bobot (contoh: jarak dalam km, biaya tol, atau latensi jaringan dalam milidetik).
* **DAG (Directed Acyclic Graph):** Graph berarah yang **tidak memiliki siklus** (tidak bisa berputar kembali ke titik awal). DAG sangat populer di dunia backend dan data engineering.

### Cara Menyimpan Graph di Memori

Ada dua cara standar merepresentasikan graph dengan jumlah vertex $V$ dan jumlah edge $E$:

| Aspek | Adjacency List | Adjacency Matrix |
| :--- | :--- | :--- |
| Bentuk | Dictionary/Array berisi daftar tetangga tiap node | Tabel/Grid 2 dimensi berukuran $V \times V$ |
| Penggunaan Memori | $O(V + E)$ (hemat untuk graph jarang/sparse) | $O(V^2)$ (boros jika node jutaan) |
| Cek koneksi A ke B | $O(\text{jumlah tetangga A})$ | $O(1)$ (langsung cek baris A kolom B) |
| Kapan dipakai | Mayoritas kasus backend (sosial media, rute, dependency) | Graph kecil yang sangat padat koneksinya |

### Algoritma Penjelajahan Dasar: BFS dan DFS

1. **BFS (Breadth-First Search):**
   * Menjelajah secara melebar, lapis demi lapis dari titik awal (jarak 1 langkah, lalu 2 langkah, dst.) menggunakan **Queue**.
   * **Keunggulan utama:** Menjamin menemukan **jalur terpendek** (*shortest path*) pada graph yang tidak berbobot (*unweighted*). Contoh: "Berapa derajat koneksi antara Anda dan seorang perekrut di LinkedIn?".
2. **DFS (Depth-First Search):**
   * Menjelajah sedalam mungkin ke satu jalur sebelum mundur (*backtrack*), menggunakan rekursi atau **Stack**.
   * **Keunggulan utama:** Mendeteksi adanya siklus (*cycle detection*, misalnya mencegah *circular dependency* antar paket atau layanan) dan mengecek apakah seluruh node saling terhubung.

### Algoritma Graph yang Wajib Diketahui Backend Engineer

#### 1. Topological Sort (pada DAG)
Mengurutkan vertex pada Directed Acyclic Graph sedemikian rupa sehingga jika ada panah $A \rightarrow B$, maka $A$ selalu muncul sebelum $B$.
* **Konteks Backend 2026/2027+:**
  * Menentukan urutan eksekusi *task* di workflow orchestrator (seperti Apache Airflow, Temporal, atau pipeline agen AI multi-langkah).
  * Menentukan urutan kompilasi modul kode atau eksekusi migrasi skema database yang saling bergantung.

#### 2. Algoritma Dijkstra
Digunakan untuk mencari jalur terpendek pada **Weighted Graph** (selama bobot edge bernilai non-negatif). Algoritma ini selalu memprioritaskan node dengan total jarak/biaya terkecil sementara menggunakan **Priority Queue (Min-Heap)**.
* **Konteks Backend:** Menentukan rute pengiriman logistik termurah/tercepat, atau memilih jalur jaringan dengan latensi terendah.

### Konteks Graph di Dunia Backend Modern

* **Microservice Dependency & Distributed Tracing:** Memetakan bagaimana puluhan microservice saling memanggil (dengan alat seperti OpenTelemetry) untuk mendeteksi *cascading failure* atau *circular call*.
* **Fraud Detection & Knowledge Graph (RAG):** Mendeteksi sindikat penipuan yang berbagi rekening bank, alamat IP, dan perangkat yang sama. Di era AI 2026/2027+, **GraphRAG** menggunakan Knowledge Graph untuk menghubungkan entitas informasi sehingga LLM memberi jawaban yang lebih terstruktur dan akurat.

### Contoh Kode: BFS Shortest Path & Topological Sort (Kahn's Algorithm)

```python
from collections import deque

def bfs_jarak_terpendek(graph: dict[str, list[str]], start: str, target: str) -> int:
    """
    Menghitung jumlah lompatan minimum (unweighted) dari start ke target.
    Kompleksitas: O(V + E).
    """
    if start == target:
        return 0

    visited = {start}
    queue = deque([(start, 0)])  # (node_saat_ini, jarak)

    while queue:
        node, jarak = queue.popleft()
        for tetangga in graph.get(node, []):
            if tetangga == target:
                return jarak + 1
            if tetangga not in visited:
                visited.add(tetangga)
                queue.append((tetangga, jarak + 1))

    return -1  # Tidak ada jalur yang menghubungkan


def topological_sort(tasks: list[str], dependencies: list[tuple[str, str]]) -> list[str]:
    """
    Mengurutkan eksekusi task berdasarkan ketergantungan (A -> B berarti A harus selesai sebelum B).
    Kompleksitas: O(V + E).
    """
    graph = {t: [] for t in tasks}
    in_degree = {t: 0 for t in tasks}

    for prereq, next_task in dependencies:
        graph[prereq].append(next_task)
        in_degree[next_task] += 1

    # Mulai dari task yang tidak memiliki ketergantungan (in_degree == 0)
    queue = deque([t for t in tasks if in_degree[t] == 0])
    urutan = []

    while queue:
        current = queue.popleft()
        urutan.append(current)
        for neighbor in graph[current]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    if len(urutan) != len(tasks):
        raise ValueError("Terdapat circular dependency (siklus) dalam daftar task!")

    return urutan


# Simulasi Topological Sort untuk Pipeline Deployment
daftar_task = ["build_docker", "run_tests", "db_migrate", "deploy_api"]
ketergantungan = [
    ("run_tests", "build_docker"),
    ("build_docker", "deploy_api"),
    ("db_migrate", "deploy_api"),
]
print("Urutan eksekusi:", topological_sort(daftar_task, ketergantungan))
```

### Latihan Mandiri Bab 4

1. Mengapa sebuah sistem pipeline (seperti Airflow) harus berbentuk DAG dan tidak boleh mengandung siklus? Apa yang terjadi pada kode `topological_sort` di atas jika ada siklus `A -> B` dan `B -> A`?
2. Anda diminta membuat fitur "Rekomendasi Teman" (*People You May Know*) hingga maksimal jarak 2 koneksi dari pengguna saat ini. Algoritma mana yang lebih tepat digunakan, BFS atau DFS? Jelaskan alasannya.

## Bab 5: Queue (Antrean, Konkurensi, dan Arsitektur Event-Driven)

### Analogi Antrean Kasir

Queue bekerja persis seperti antrean di kasir minimarket: pelanggan yang datang lebih awal akan dilayani lebih awal. Prinsip ini disebut **FIFO (First-In, First-Out)**.

Operasi dasar pada Queue hanya ada dua, dan keduanya harus berjalan dalam waktu konstan **$O(1)$**:
* **Enqueue:** Menambahkan elemen baru ke bagian paling belakang (*rear/tail*).
* **Dequeue:** Mengambil dan menghapus elemen dari bagian paling depan (*front/head*).

### Jebakan Pemula: Mengapa `list.pop(0)` Berbahaya?

Di Python, pemula sering membuat antrean memakai `list` biasa: menambah data dengan `list.append(x)` dan mengambil data dengan `list.pop(0)`.

Secara fungsional memang berjalan, tetapi secara performa sangat buruk. Saat elemen index ke-0 dihapus dari array/list, seluruh elemen di belakangnya (indeks 1, 2, 3, ..., $n-1$) harus digeser satu langkah ke kiri! Artinya `list.pop(0)` memakan waktu **$O(n)$**. Jika antrean memiliki 100.000 tugas, CPU akan habis hanya untuk menggeser array.

Solusinya di Python adalah menggunakan `collections.deque` (*Double-Ended Queue*), yang diimplementasikan sebagai *doubly linked list* dari blok-blok array sehingga `append()` dan `popleft()` sama-sama **$O(1)$**.

### Variasi Queue yang Penting

1. **Circular Queue (Ring Buffer):** Memanfaatkan array berukuran tetap di mana indeks belakang bisa melingkar kembali ke indeks 0 jika slot depan sudah kosong. Sangat hemat memori dan sering dipakai di sistem *low-level*, buffering jaringan, serta audio/video streaming.
2. **Deque (Double-Ended Queue):** Mendukung tambah dan hapus dari sisi depan maupun belakang dalam $O(1)$. Berguna untuk algoritma *Sliding Window* (seperti menghitung rata-rata latensi 5 menit terakhir).
3. **Priority Queue:** Antrean yang tidak murni FIFO, melainkan mendahulukan item dengan prioritas tertinggi (atau angka terkecil). Di balik layar, struktur ini dibangun menggunakan **Heap** ($O(\log n)$ per enqueue/dequeue). Contoh: memproses antrean pembayaran VIP sebelum notifikasi newsletter.

### Queue di Dunia Backend Modern (2026/2027+)

Di arsitektur backend modern, Queue naik kelas dari sekadar struktur data di memori menjadi komponen infrastruktur terpisah yang disebut **Message Queue / Message Broker** (seperti RabbitMQ, Apache Kafka, Redis Streams, Amazon SQS, atau NATS).

#### Mengapa Backend Membutuhkan Message Queue?
1. **Asynchronous Processing:** Jika user mengunggah video atau memicu proses AI/LLM yang butuh waktu 15 detik, jangan tahan HTTP request selama 15 detik (karena koneksi bisa timeout dan server kehabisan thread/worker). Masukkan tugas tersebut ke Queue, langsung balas user dengan `202 Accepted`, lalu biarkan **Worker** di belakang layar memproses antrean.
2. **Load Leveling & Backpressure:** Saat terjadi flash sale dan trafik melonjak 10x lipat, database Anda bisa tumbang jika menerima semua penulisan secara langsung. Queue bertindak sebagai peredam kejut (*shock absorber*): lonjakan request ditampung rapi di antrean, dan worker mengambilnya sesuai kecepatan maksimal yang sanggup ditahan oleh database.
3. **Decoupling (Pemisahan Layanan):** Layanan Order cukup mengirim pesan `"OrderCreated"` ke Queue tanpa perlu tahu apakah yang mendengarkannya nanti adalah layanan Email, layanan Gudang, atau layanan Analitik.

#### Konsep Kritis Produksi untuk Queue
* **Idempotency:** Dalam jaringan terdistribusi, pesan bisa saja terkirim dua kali (*at-least-once delivery*). Worker Anda harus dirancang agar memproses pesan yang sama dua kali tidak menimbulkan efek ganda (misalnya tidak memotong saldo user dua kali dengan mengecek `idempotency_key`).
* **Retry & Exponential Backoff:** Jika worker gagal memproses pesan karena layanan pihak ketiga sedang down, jangan langsung menyerah atau mengulang terus-menerus setiap milidetik. Tunggu dengan jeda meningkat (misal 2 detik, 4 detik, 8 detik).
* **Dead Letter Queue (DLQ):** Jika pesan tetap gagal setelah batas percobaan maksimal (misal 5 kali karena datanya korup), pindahkan pesan tersebut ke antrean khusus bernama DLQ agar tidak menyumbat pesan-pesan sehat di belakangnya, lalu periksa secara manual atau otomatis.

### Contoh Kode: Priority Queue & Simulasi Worker Sederhana

```python
import heapq
from collections import deque

# 1. Menggunakan deque untuk antrean FIFO berkecepatan O(1)
antrean_fifo = deque()
antrean_fifo.append("kirim_email_user_1")
antrean_fifo.append("kirim_email_user_2")
tugas_pertama = antrean_fifo.popleft()  # O(1)
print("Diproses FIFO:", tugas_pertama)


# 2. Menggunakan heapq untuk Priority Queue (Min-Heap)
# Format tuple: (prioritas, urutan_masuk, nama_tugas)
# Angka prioritas lebih kecil = lebih mendesak
antrean_prioritas = []
heapq.heappush(antrean_prioritas, (3, 1, "generate_laporan_bulanan"))
heapq.heappush(antrean_prioritas, (1, 2, "verifikasi_pembayaran_otp"))
heapq.heappush(antrean_prioritas, (2, 3, "kirim_notifikasi_pesanan"))

print("\nUrutan eksekusi berdasarkan prioritas:")
while antrean_prioritas:
    prioritas, _, nama_tugas = heapq.heappop(antrean_prioritas)
    print(f"[Prioritas {prioritas}] Menjalankan: {nama_tugas}")
```

### Latihan Mandiri Bab 5

1. Mengapa sebuah API endpoint yang terhubung langsung ke proses pembuatan PDF atau pemanggilan model AI berdurasi lama sebaiknya tidak memprosesnya secara sinkron (*synchronous*), dan bagaimana Queue menyelesaikan masalah ini?
2. Apa fungsi Dead Letter Queue (DLQ) dan apa risikonya jika sistem antrean Anda tidak memilikinya?

## Bab 6: Studi Kasus Integrasi dan Panduan Memilih Struktur Data

### Studi Kasus Mini: Sistem Pemrosesan Pesanan E-Commerce

Bayangkan Anda merancang backend untuk memproses pesanan pada hari promo besar. Mari kita lihat bagaimana kelima topik dalam buku ini bekerja bersama dalam satu alur nyata:

1. **Rate Limiter & Cache Produk (Hashing):** Saat ribuan request masuk, API Gateway mengecek kuota per user menggunakan **Hash Table** di Redis ($O(1)$) dan mengambil detail produk dari cache agar tidak membebani database.
2. **Pencarian Katalog & Filter Harga (Tree):** Jika user mencari produk berdasarkan rentang harga `Rp100.000 - Rp500.000` atau mengetik di kolom pencarian, database menggunakan **B+ Tree Index** ($O(\log n)$) dan layanan pencarian menggunakan **Trie** untuk *autocomplete*.
3. **Antrean Checkout (Queue):** Saat user menekan tombol "Bayar", sistem memasukkan tugas pembuatan invoice dan pemotongan stok ke **Message Queue** (atau **Priority Queue** untuk pembayaran instan) agar API tetap responsif di bawah lonjakan trafik.
4. **Alur Persetujuan & Rekomendasi (Graph):** Di balik layar, alur pemenuhan pesanan (Cek Stok -> Pembayaran -> Pengemasan -> Pengiriman) dimodelkan sebagai **DAG** agar langkahnya berurutan dengan benar, sementara kurir memilih rute pengantaran optimal menggunakan **Dijkstra**.
5. **Audit Performa (Complexity):** Sebelum merilis fitur laporan transaksi harian, Anda memastikan fungsi agregasi berjalan dalam $O(n)$ menggunakan dictionary, bukan $O(n^2)$ dengan nested loop, agar worker tidak mengalami timeout.

### Cheat Sheet: Panduan Memilih Struktur Data

| Kebutuhan Masalah di Backend | Struktur Data / Algoritma yang Tepat | Kompleksitas Utama |
| :--- | :--- | :--- |
| Lookup cepat berdasarkan ID atau Key unik | Hash Table (`dict`, `set`, Redis) | $O(1)$ rata-rata |
| Data terurut dan query rentang (`<`, `>`, `BETWEEN`) | B+ Tree (Database Index) / Balanced BST | $O(\log n)$ |
| Pencarian awalan kata (*autocomplete*, routing URL) | Trie (Prefix Tree) | $O(L)$ panjang kata |
| Selalu mengambil item terkecil/terbesar atau prioritas | Heap / Priority Queue | $O(1)$ peek, $O(\log n)$ push/pop |
| Memproses tugas sesuai urutan kedatangan (FIFO) | Queue (`deque`) / Message Broker | $O(1)$ |
| Menelusuri jalur terpendek tanpa bobot | Graph + BFS | $O(V + E)$ |
| Menelusuri jalur terpendek dengan bobot/biaya | Graph + Dijkstra | $O((V + E) \log V)$ |
| Mengurutkan tugas yang memiliki ketergantungan | DAG + Topological Sort | $O(V + E)$ |

### Peta Jalan Latihan Bertahap untuk Pemula

Agar pemahaman Anda tidak hanya berhenti di teori, terapkan langkah berikut secara bertahap:

1. **Minggu 1-2 (Complexity & Hashing):** Biasakan menghitung kompleksitas setiap fungsi yang Anda tulis. Latih soal-soal dasar pengelompokan data dan pencarian pasangan nilai (seperti *Two Sum* atau *Group Anagrams*) untuk membiasakan diri mengganti nested loop dengan Hash Table.
2. **Minggu 3-4 (Tree & Database):** Implementasikan BST dan Trie sederhana dari nol tanpa library eksternal, lalu praktikkan membuat `EXPLAIN ANALYZE` di PostgreSQL/MySQL untuk melihat langsung bagaimana database memilih *Index Scan* (B+ Tree) dibanding *Sequential Scan*.
3. **Minggu 5-6 (Queue & Graph):** Buat aplikasi mini Producer-Consumer menggunakan Python `deque` atau Redis/RabbitMQ lokal. Setelah itu, latih BFS dan DFS pada matriks atau daftar ketergantungan sederhana (seperti mendeteksi siklus pada daftar modul).

Fondasi yang kuat di lima pilar ini akan membuat Anda jauh lebih siap menghadapi tantangan arsitektur backend apa pun—baik membangun API berkecepatan tinggi, mengelola database berskala besar, maupun mengorkestrasi layanan AI modern di tahun-tahun mendatang.
