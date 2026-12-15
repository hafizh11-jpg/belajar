# Panduan Praktis MonoGame 2D Side-View: Membangun Game Offline Single-Player (Edisi 2026/2027+)

Buku ini disusun untuk pemula yang ingin memahami cara kerja pembuatan game 2D *side-view* (tampak samping, seperti *platformer* atau *side-scroller*) secara offline dan *single-player* menggunakan framework **MonoGame** dan bahasa pemrograman **C#** pada ekosistem **.NET modern**.

Semua penjelasan di dalam buku ini menggunakan istilah teknis standar industri game, tetapi dijabarkan langkah demi langkah agar mudah diikuti meskipun Anda baru pertama kali membuat game.

## Daftar Isi

1. Pendahuluan: Mengenal MonoGame di Era 2026/2027+
2. Bab 1: Persiapan Lingkungan Pengembangan
3. Bab 2: Arsitektur Game Loop dan Siklus Hidup MonoGame
4. Bab 3: Mengelola Asset dengan Content Pipeline (MGCB)
5. Bab 4: Menggambar Sprite, Animasi, dan Latar Belakang
6. Bab 5: Input Pemain, Kecepatan, dan Gravitasi Side-View
7. Bab 6: Tilemap dan Deteksi Tabrakan (AABB Collision)
8. Bab 7: Kamera 2D dan Efek Parallax
9. Bab 8: Musuh, Item Koleksi, Audio, dan Manajemen State
10. Bab 9: Menyimpan Progres Game Secara Offline (Save/Load JSON)
11. Bab 10: Build dan Distribusi Game Offline
12. Lampiran: Panduan Menggunakan Asset Gambar Latihan

## Pendahuluan: Mengenal MonoGame di Era 2026/2027+

### Apa Itu MonoGame?

**MonoGame** adalah sebuah *framework* pembuatan game sumber terbuka (*open-source*) berbasis C# dan .NET. MonoGame merupakan penerus dari Microsoft XNA Framework dan telah digunakan untuk membangun berbagai game komersial ternama seperti *Celeste*, *Stardew Valley*, dan *Streets of Rage 4*.

Berbeda dengan *game engine* visual seperti Unity atau Godot yang menyediakan antarmuka *drag-and-drop*, MonoGame adalah **code-first framework**. Artinya, Anda menulis logika game, sistem fisika, kamera, dan manajemen objek langsung menggunakan kode C#. Pendekatan ini sangat bagus untuk pemula yang ingin benar-benar memahami fondasi cara kerja sebuah game di balik layar.

### Kondisi MonoGame di Tahun 2026/2027+

Memasuki era 2026 dan seterusnya, MonoGame (mulai versi **3.8.4 / 3.8.5+**) telah mengalami pembaruan arsitektur yang signifikan:

| Aspek Teknis | Standar Modern (2026/2027+) | Keterangan untuk Pemula |
| :--- | :--- | :--- |
| **Versi .NET** | .NET 8 (minimum), .NET 9 / .NET 10 LTS (disarankan) | Mendukung fitur C# modern dan performa tinggi. |
| **Target Platform Desktop** | `DesktopGL`, `DesktopVK` (Vulkan), `WindowsDX12` | `DesktopGL` paling stabil untuk pemula lintas OS; `DesktopVK` dan `WindowsDX12` adalah backend native terbaru di 3.8.5+. |
| **Content Tool (MGCB)** | Local Tool (`.config/dotnet-tools.json`) | Tidak lagi diinstal secara global agar tiap proyek punya versi alat yang konsisten. |
| **Arsitektur Backend** | Native Backend (C/C++ terpadu) | Mengurangi ketergantungan pada pustaka pihak ketiga yang usang dan mendukung Native AOT. |

## Bab 1: Persiapan Lingkungan Pengembangan

Untuk membuat game 2D *side-view* offline dengan MonoGame, Anda hanya membutuhkan dua komponen utama: **.NET SDK** dan **Editor Kode** (Visual Studio Code, Visual Studio 2022+, atau JetBrains Rider).

### Langkah 1: Instalasi .NET SDK

Unduh dan instal **.NET 9 SDK** atau **.NET 10 SDK** (pilih versi LTS terbaru) dari situs resmi Microsoft. Setelah terinstal, buka terminal (Command Prompt, PowerShell, atau Terminal Linux/macOS) dan pastikan perintah berikut berjalan:

```bash
dotnet --version
```

### Langkah 2: Instalasi Template MonoGame

Pasang template proyek MonoGame melalui terminal dengan perintah:

```bash
dotnet new install MonoGame.Templates.CSharp
```

### Langkah 3: Membuat Proyek Game 2D Pertama

Buat folder baru bernama `PetualanganSideView`, masuk ke folder tersebut, lalu buat proyek menggunakan template `mgdesktopgl` (kompatibel di Windows, Linux, dan macOS):

```bash
mkdir PetualanganSideView
cd PetualanganSideView
dotnet new mgdesktopgl -n PetualanganSideView
```

### Memahami Struktur Proyek

Setelah proyek dibuat, Anda akan melihat beberapa file penting:

1. **`PetualanganSideView.csproj`**: File konfigurasi proyek yang menentukan target `.NET` (misalnya `<TargetFramework>net9.0</TargetFramework>`) dan paket NuGet `MonoGame.Framework.DesktopGL`.
2. **`.config/dotnet-tools.json`**: File konfigurasi *local tool* untuk menjalankan **MGCB Editor** (alat pengolah asset gambar dan suara).
3. **`Content/Content.mgcb`**: Daftar semua asset game (gambar, suara, font) yang akan dikompilasi oleh MonoGame.
4. **`Program.cs`**: Titik masuk (*entry point*) aplikasi yang menjalankan kelas `Game1`.
5. **`Game1.cs`**: Inti dari game Anda tempat semua logika pembaruan dan penggambaran berada.

Jalankan proyek untuk memastikan semuanya terpasang dengan benar:

```bash
dotnet run
```

Jika muncul jendela kosong berwarna biru cerah (`CornflowerBlue`), artinya lingkungan pengembangan Anda sudah siap.

## Bab 2: Arsitektur Game Loop dan Siklus Hidup MonoGame

Setiap game berjalan di dalam sebuah perulangan terus-menerus yang disebut **Game Loop**. Di dalam `Game1.cs`, MonoGame sudah menyediakan kerangka *Game Loop* tersebut melalui beberapa *method* utama.

### Siklus Hidup Kelas `Game`

1. **Constructor (`Game1()`)**: Dipanggil sekali saat objek game dibuat. Digunakan untuk mengatur `GraphicsDeviceManager` (seperti resolusi layar) dan direktori `Content.RootDirectory = "Content"`.
2. **`Initialize()`**: Dipanggil sekali sebelum game mulai berjalan. Digunakan untuk inisialisasi variabel logika, ukuran jendela, atau struktur data yang tidak membutuhkan pemuatan asset gambar/suara.
3. **`LoadContent()`**: Dipanggil sekali setelah `Initialize()`. Di sinilah `SpriteBatch` dibuat dan semua tekstur (`Texture2D`), audio (`SoundEffect`), serta font (`SpriteFont`) dimuat ke memori (RAM/VRAM).
4. **`Update(GameTime gameTime)`**: Dipanggil berulang kali setiap *frame* (secara bawaan 60 kali per detik). Tempat memproses input keyboard/gamepad, pergerakan karakter, gravitasi, tabrakan, dan logika AI musuh.
5. **`Draw(GameTime gameTime)`**: Dipanggil setelah `Update` untuk membersihkan layar dan menggambar semua sprite ke layar.

### Konsep Penting: Delta Time (`ElapsedGameTime`)

Pemula sering kali menggerakkan karakter dengan kode seperti `posisi.X += 5;`. Cara ini bermasalah karena kecepatan game akan bergantung pada kecepatan *frame rate* (FPS) komputer pemain. Jika komputer berjalan pada 120 FPS, karakter akan bergerak dua kali lebih cepat dibandingkan pada 60 FPS.

Solusinya adalah menggunakan **Delta Time**, yaitu selisih waktu antara *frame* sebelumnya dan *frame* saat ini:

```csharp
float deltaTime = (float)gameTime.ElapsedGameTime.TotalSeconds;
posisi.X += kecepatan * deltaTime;
```

Dengan mengalikan kecepatan (dalam satuan **piksel per detik**) dengan `deltaTime`, karakter akan bergerak dengan kecepatan nyata yang sama persis di komputer mana pun.

## Bab 3: Mengelola Asset dengan Content Pipeline (MGCB)

MonoGame tidak langsung membaca file `.png` atau `.wav` mentah saat game dirilis. Sebaliknya, MonoGame menggunakan **Content Pipeline** untuk mengonversi file mentah menjadi format biner teroptimasi berekstensi `.xnb`.

### Membuka MGCB Editor

Jalankan perintah berikut di folder proyek Anda untuk membuka antarmuka grafis MGCB Editor:

```bash
dotnet mgcb-editor Content/Content.mgcb
```

Untuk menambahkan asset gambar (misalnya `player_sheet.png`):
1. Klik kanan pada node **Content** di panel kiri.
2. Pilih **Add > Existing Item...** lalu pilih file gambar Anda.
3. Simpan perubahan (`Ctrl+S`).

### Memuat dan Menggambar Tekstur dengan `SpriteBatch`

Di dalam `Game1.cs`, deklarasikan `Texture2D` dan muat di `LoadContent()`:

```csharp
private Texture2D _playerTexture;

protected override void LoadContent()
{
    _spriteBatch = new SpriteBatch(GraphicsDevice);
    _playerTexture = Content.Load<Texture2D>("player_sheet");
}
```

Perhatikan bahwa Anda tidak perlu menulis ekstensi `.png` saat memanggil `Content.Load`.

### Menggambar Pixel Art agar Tetap Tajam

Secara bawaan, MonoGame menggunakan penyaringan linear (*Linear Filtering*) yang membuat gambar *pixel art* terlihat buram saat diperbesar. Untuk menjaga ketajaman piksel pada game 2D *side-view*, selalu gunakan `SamplerState.PointClamp` di dalam `SpriteBatch.Begin()`:

```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    _spriteBatch.Begin(samplerState: SamplerState.PointClamp);
    _spriteBatch.Draw(_playerTexture, new Vector2(100, 200), Color.White);
    _spriteBatch.End();

    base.Draw(gameTime);
}
```

## Bab 4: Menggambar Sprite, Animasi, dan Latar Belakang

Pada game 2D *side-view*, karakter jarang disimpan sebagai gambar terpisah per gerakan. Biasanya, semua pose gerakan digabungkan ke dalam satu gambar besar yang disebut **Sprite Sheet**.

### Cara Kerja Pemotongan Frame (`sourceRectangle`)

Misalkan Anda memiliki *sprite sheet* berukuran 128x32 piksel yang berisi 4 *frame* animasi berjejer secara horizontal (masing-masing *frame* berukuran 32x32 piksel):
- Frame 0 (Diam / *Idle*): `X = 0, Y = 0, Width = 32, Height = 32`
- Frame 1 (Lari 1): `X = 32, Y = 0, Width = 32, Height = 32`
- Frame 2 (Lari 2): `X = 64, Y = 0, Width = 32, Height = 32`
- Frame 3 (Lompat): `X = 96, Y = 0, Width = 32, Height = 32`

Anda cukup menghitung kotak potongannya menggunakan `Rectangle`:

```csharp
Rectangle sourceRect = new Rectangle(currentFrame * frameWidth, 0, frameWidth, frameHeight);
```

### Kelas Pembantu `AnimatedSprite`

Agar kode tetap rapi, buat kelas terpisah bernama `AnimatedSprite.cs` untuk mengatur pergantian *frame* berdasarkan waktu:

```csharp
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace PetualanganSideView;

public class AnimatedSprite
{
    private readonly Texture2D _texture;
    private readonly int _frameWidth;
    private readonly int _frameHeight;
    private float _timer;
    private float _frameDuration = 0.15f; // detik per frame
    public int CurrentFrame { get; set; }

    public AnimatedSprite(Texture2D texture, int frameWidth, int frameHeight)
    {
        _texture = texture;
        _frameWidth = frameWidth;
        _frameHeight = frameHeight;
    }

    public void UpdateAnimation(GameTime gameTime, int startFrame, int endFrame)
    {
        _timer += (float)gameTime.ElapsedGameTime.TotalSeconds;
        if (_timer >= _frameDuration)
        {
            _timer -= _frameDuration;
            CurrentFrame++;
            if (CurrentFrame > endFrame || CurrentFrame < startFrame)
            {
                CurrentFrame = startFrame;
            }
        }
    }

    public void Draw(SpriteBatch spriteBatch, Vector2 position, bool flipLeft, float scale = 2f)
    {
        Rectangle source = new Rectangle(CurrentFrame * _frameWidth, 0, _frameWidth, _frameHeight);
        SpriteEffects effect = flipLeft ? SpriteEffects.FlipHorizontally : SpriteEffects.None;

        spriteBatch.Draw(
            _texture,
            position,
            source,
            Color.White,
            0f,
            Vector2.Zero,
            scale,
            effect,
            0f
        );
    }
}
```

Dengan `SpriteEffects.FlipHorizontally`, Anda tidak perlu menggambar ulang karakter yang menghadap ke kiri; cukup balikkan gambar secara horizontal saat pemain berjalan ke kiri.

## Bab 5: Input Pemain, Kecepatan, dan Gravitasi Side-View

Pada perspektif *side-view*, dunia game dipengaruhi oleh gravitasi ke arah bawah (sumbu **Y positif** dalam koordinat layar MonoGame). Titik `(0, 0)` berada di **pojok kiri atas** layar.

### Membaca Input Keyboard Secara Akurat

Untuk gerakan berjalan (kiri/kanan), kita mengecek apakah tombol sedang ditahan (`IsKeyDown`). Namun untuk melompat, kita harus mengecek apakah tombol **baru saja ditekan** pada *frame* ini agar karakter tidak terus-menerus melompat saat tombol ditahan:

```csharp
private KeyboardState _prevKeyboard;
private KeyboardState _currKeyboard;

// Di dalam Update():
_currKeyboard = Keyboard.GetState();

bool baruTekanLompat = _currKeyboard.IsKeyDown(Keys.Space) && _prevKeyboard.IsKeyUp(Keys.Space);

// Simpan state untuk frame berikutnya di akhir Update()
_prevKeyboard = _currKeyboard;
```

### Logika Fisika Pemain (Kecepatan & Gravitasi)

Berikut contoh struktur kelas `Player.cs` untuk mengatur gerak horizontal, gravitasi, dan lompatan:

```csharp
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Input;

namespace PetualanganSideView;

public class Player
{
    public Vector2 Position;
    public Vector2 Velocity;
    public bool IsGrounded;
    public bool FacingLeft;

    public int Width = 48;
    public int Height = 64;

    private const float MoveSpeed = 240f;     // piksel per detik
    private const float Gravity = 1200f;      // percepatan ke bawah
    private const float JumpForce = -520f;    // kecepatan awal ke atas (Y negatif)
    private const float MaxFallSpeed = 700f;

    public Rectangle Bounds => new Rectangle((int)Position.X, (int)Position.Y, Width, Height);

    public void HandleInput(KeyboardState curr, KeyboardState prev)
    {
        Velocity.X = 0f;

        if (curr.IsKeyDown(Keys.A) || curr.IsKeyDown(Keys.Left))
        {
            Velocity.X = -MoveSpeed;
            FacingLeft = true;
        }
        else if (curr.IsKeyDown(Keys.D) || curr.IsKeyDown(Keys.Right))
        {
            Velocity.X = MoveSpeed;
            FacingLeft = false;
        }

        bool jumpPressed = (curr.IsKeyDown(Keys.Space) || curr.IsKeyDown(Keys.W) || curr.IsKeyDown(Keys.Up))
                        && (prev.IsKeyUp(Keys.Space) && prev.IsKeyUp(Keys.W) && prev.IsKeyUp(Keys.Up));

        if (jumpPressed && IsGrounded)
        {
            Velocity.Y = JumpForce;
            IsGrounded = false;
        }
    }

    public void ApplyGravity(float deltaTime)
    {
        Velocity.Y += Gravity * deltaTime;
        if (Velocity.Y > MaxFallSpeed)
        {
            Velocity.Y = MaxFallSpeed;
        }
    }
}
```

## Bab 6: Tilemap dan Deteksi Tabrakan (AABB Collision)

Game *side-view* membangun level dari kotak-kotak seragam yang disebut **Tile** (ubin). Kumpulan *tile* disusun menggunakan matriks array dua dimensi (`int[,]`).

### Contoh Representasi Tilemap

Angka `0` berarti ruang kosong (udara), angka `1` berarti tanah/platform padat:

```csharp
int[,] levelMap = new int[,]
{
    { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 },
    { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 },
    { 0, 0, 0, 1, 1, 1, 0, 0, 0, 0, 0, 0 },
    { 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0 },
    { 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1 }
};
```

### Resolusi Tabrakan AABB (Axis-Aligned Bounding Box)

Kesalahan paling umum pemula adalah menggerakkan sumbu X dan Y bersamaan, lalu mengecek tabrakan. Hal tersebut membuat karakter sering tersangkut di sudut dinding.

Aturan emasnya adalah **pisahkan pergerakan dan pengecekan tabrakan menjadi dua tahap**:
1. Gerakkan posisi X, lalu periksa dan perbaiki tabrakan horizontal.
2. Gerakkan posisi Y, lalu periksa dan perbaiki tabrakan vertikal.

```csharp
public void MoveAndCollide(Player player, List<Rectangle> solidTiles, float deltaTime)
{
    // Tahap 1: Gerak Horizontal (X)
    player.Position.X += player.Velocity.X * deltaTime;
    Rectangle playerRect = player.Bounds;

    foreach (var tile in solidTiles)
    {
        if (playerRect.Intersects(tile))
        {
            if (player.Velocity.X > 0) // Menabrak dinding kanan
                player.Position.X = tile.Left - player.Width;
            else if (player.Velocity.X < 0) // Menabrak dinding kiri
                player.Position.X = tile.Right;

            player.Velocity.X = 0;
            playerRect = player.Bounds;
        }
    }

    // Tahap 2: Gerak Vertikal (Y)
    player.Position.Y += player.Velocity.Y * deltaTime;
    player.IsGrounded = false;
    playerRect = player.Bounds;

    foreach (var tile in solidTiles)
    {
        if (playerRect.Intersects(tile))
        {
            if (player.Velocity.Y > 0) // Mendarat di atas lantai
            {
                player.Position.Y = tile.Top - player.Height;
                player.Velocity.Y = 0;
                player.IsGrounded = true;
            }
            else if (player.Velocity.Y < 0) // Membentur atap
            {
                player.Position.Y = tile.Bottom;
                player.Velocity.Y = 0;
            }

            playerRect = player.Bounds;
        }
    }
}
```

Metode ini sangat stabil, ringan, dan menjadi dasar hampir semua game *platformer* 2D klasik.

## Bab 7: Kamera 2D dan Efek Parallax

Jika level Anda lebih lebar daripada jendela layar (misalnya lebar level 3000 piksel sedangkan layar 1280x720 piksel), Anda membutuhkan **Kamera 2D**.

### Transformasi Matriks pada `SpriteBatch`

Di MonoGame, kamera bekerja dengan menggeser seluruh dunia game ke arah yang berlawanan menggunakan matriks transformasi (`Matrix`) yang dimasukkan ke dalam `SpriteBatch.Begin(transformMatrix: ...)`.

```csharp
using Microsoft.Xna.Framework;

namespace PetualanganSideView;

public class Camera2D
{
    public Vector2 Position { get; private set; }
    public Matrix Transform { get; private set; }

    public void Follow(Vector2 targetCenter, int screenWidth, int screenHeight, int levelWidth, int levelHeight)
    {
        float camX = targetCenter.X - (screenWidth / 2f);
        float camY = targetCenter.Y - (screenHeight / 2f);

        // Clamping: Mencegah kamera menampilkan area kosong di luar batas level
        camX = MathHelper.Clamp(camX, 0, MathHelper.Max(0, levelWidth - screenWidth));
        camY = MathHelper.Clamp(camY, 0, MathHelper.Max(0, levelHeight - screenHeight));

        Position = new Vector2(camX, camY);
        Transform = Matrix.CreateTranslation(-Position.X, -Position.Y, 0f);
    }
}
```

Cara memakainya di `Draw()`:

```csharp
// 1. Gambar UI atau latar belakang statis tanpa transformMatrix
_spriteBatch.Begin(samplerState: SamplerState.PointClamp);
_spriteBatch.Draw(_bgTexture, Vector2.Zero, Color.White);
_spriteBatch.End();

// 2. Gambar dunia game (tile, musuh, pemain) dengan transformMatrix kamera
_spriteBatch.Begin(samplerState: SamplerState.PointClamp, transformMatrix: _camera.Transform);
// Gambar tilemap, koin, musuh, dan pemain di sini
_spriteBatch.End();
```

### Efek Parallax Sederhana

Untuk membuat latar belakang terasa memiliki kedalaman, geser posisi gambar latar belakang dengan faktor pengali lebih kecil dari kamera (misalnya `0.3f`):

```csharp
Vector2 bgPos = new Vector2(-_camera.Position.X * 0.3f, 0);
```

## Bab 8: Musuh, Item Koleksi, Audio, dan Manajemen State

### Musuh Patroli Sederhana

Musuh di game *side-view* dapat bergerak bolak-balik di antara dua titik batas (`minX` dan `maxX`):

```csharp
public void UpdatePatrol(float deltaTime)
{
    Position.X += Speed * Direction * deltaTime;
    if (Position.X <= MinX)
    {
        Position.X = MinX;
        Direction = 1; // Balik ke kanan
    }
    else if (Position.X >= MaxX)
    {
        Position.X = MaxX;
        Direction = -1; // Balik ke kiri
    }
}
```

### Audio Offline (`SoundEffect` vs `Song`)

MonoGame membedakan dua jenis audio:
- **`SoundEffect`**: Untuk efek suara singkat (lompat, mengambil koin, terkena serangan). Biasanya berformat `.wav`. Dapat diputar bersamaan berkali-kali dengan `sound.Play()`.
- **`Song`**: Untuk musik latar berdurasi panjang. Biasanya berformat `.ogg` atau `.mp3`. Diputar menggunakan `MediaPlayer.Play(song)` dan `MediaPlayer.IsRepeating = true`.

### Manajemen State Game

Game *single-player* yang utuh memiliki alur menu, permainan aktif, jeda (*pause*), dan layar kalah/menang. Gunakan `enum` sederhana untuk memisahkan logika `Update` dan `Draw`:

```csharp
public enum GameState
{
    MainMenu,
    Playing,
    Paused,
    GameOver
}
```

Di dalam `Update()`, gunakan blok `switch (CurrentState)` sehingga saat game berada di `Paused` atau `MainMenu`, fisika karakter dan musuh tidak ikut berjalan.

## Bab 9: Menyimpan Progres Game Secara Offline (Save/Load JSON)

Karena game Anda bersifat *offline single-player*, data progres (seperti skor tertinggi, level terakhir, atau jumlah koin) disimpan langsung ke penyimpanan lokal komputer pemain menggunakan pustaka bawaan **.NET**, yaitu `System.Text.Json`.

### Menentukan Lokasi Penyimpanan yang Aman

Jangan menyimpan file save di folder instalasi game (karena sering diblokir izin tulis oleh sistem operasi). Gunakan folder data aplikasi lokal resmi milik sistem operasi:

```csharp
using System;
using System.IO;
using System.Text.Json;

namespace PetualanganSideView;

public class SaveData
{
    public int HighScore { get; set; }
    public int LastUnlockedLevel { get; set; }
    public int CoinsCollected { get; set; }
}

public static class SaveManager
{
    private static readonly string SaveFolder = Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
        "PetualanganSideView"
    );

    private static readonly string SaveFilePath = Path.Combine(SaveFolder, "savegame.json");

    public static void Save(SaveData data)
    {
        Directory.CreateDirectory(SaveFolder);
        string json = JsonSerializer.Serialize(data, new JsonSerializerOptions { WriteIndented = true });
        File.WriteAllText(SaveFilePath, json);
    }

    public static SaveData Load()
    {
        if (!File.Exists(SaveFilePath))
        {
            return new SaveData { HighScore = 0, LastUnlockedLevel = 1, CoinsCollected = 0 };
        }

        string json = File.ReadAllText(SaveFilePath);
        return JsonSerializer.Deserialize<SaveData>(json) ?? new SaveData();
    }
}
```

## Bab 10: Build dan Distribusi Game Offline

Setelah game selesai dibuat, Anda dapat membungkusnya menjadi aplikasi mandiri (*self-contained*) sehingga pemain dapat memainkannya secara offline tanpa perlu menginstal .NET SDK terlebih dahulu.

### Perintah Publish untuk Windows (64-bit)

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

### Perintah Publish untuk Linux (64-bit)

```bash
dotnet publish -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true
```

### Perintah Publish untuk macOS (Apple Silicon)

```bash
dotnet publish -c Release -r osx-arm64 --self-contained true
```

Hasil kompilasi akan berada di dalam folder `bin/Release/net9.0/<runtime-id>/publish/`. Folder tersebut berisi file eksekusi game beserta folder `Content/` yang siap dibagikan atau dimainkan secara offline.

## Lampiran: Panduan Menggunakan Asset Gambar Latihan

Bersama buku ini, tersedia 4 paket asset gambar latihan bertema *pixel art* 2D *side-view* yang dapat langsung Anda pakai untuk mempraktikkan Bab 3 hingga Bab 8:

1. **Sprite Sheet Karakter Pemain** (4 *frame* berjejer horizontal: diam, lari 1, lari 2, lompat).
2. **Tileset Platform & Koin** (blok tanah berumput, blok batu bata, peti kayu, dan koin emas).
3. **Sprite Sheet Musuh Slime** (2 *frame* animasi bergerak).
4. **Latar Belakang Hutan Parallax** (pemandangan hutan dan pegunungan 16:9).

### Tips Penting Saat Memakai Asset Gambar

Jika gambar *sprite sheet* yang Anda unduh memiliki latar belakang berwarna solid (misalnya putih atau magenta) dan belum transparan, Anda dapat menghapus warna latar belakang tersebut secara otomatis di dalam MGCB Editor tanpa perlu aplikasi edit gambar tambahan:

1. Buka file `Content/Content.mgcb` melalui **MGCB Editor**.
2. Klik gambar sprite Anda di panel kiri.
3. Pada panel **Properties** di kanan bawah, ubah **ColorKeyEnabled** menjadi `True`.
4. Atur **ColorKeyColor** sesuai warna latar belakang gambar (misalnya `255, 255, 255, 255` untuk putih murni atau `255, 0, 255, 255` untuk magenta).
5. Simpan (`Ctrl+S`), dan MonoGame akan otomatis membuat latar belakang tersebut menjadi transparan saat dikompilasi ke `.xnb`.

Untuk memotong *sprite sheet* dengan ukuran yang presisi, periksa dimensi piksel gambar Anda (misalnya lebar total `W` dan tinggi `H`), lalu bagi lebar `W` dengan jumlah *frame* (contoh: `frameWidth = texture.Width / 4`) agar `sourceRectangle` selalu tepat di tengah setiap karakter.
