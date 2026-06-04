# Tugas-praktikum-materi-10
Struktur folder tree
# Class Node digunakan untuk merepresentasikan file atau folder
class Node:
    def __init__(self, name, type):
        self.name = name          # Nama file atau folder
        self.type = type          # Tipe node: "file" atau "folder"
        self.children = []        # Menyimpan daftar anak (subfolder atau file)


# Fungsi untuk menampilkan struktur file system
def display_filesystem(root, level=0):
    # Menampilkan nama node sesuai level hierarki
    print("  " * level + "- " + root.name + " (" + root.type + ")")

    # Menampilkan seluruh anak secara rekursif
    for child in root.children:
        display_filesystem(child, level + 1)


# ==========================
# Contoh Penggunaan Program
# ==========================

# Membuat folder utama (root)
root = Node("root", "folder")

# Membuat folder dan file
folder1 = Node("folder1", "folder")
file1 = Node("file1.txt", "file")
file2 = Node("file2.txt", "file")

# Menyusun struktur pohon
root.children.append(folder1)  # folder1 berada di dalam root
root.children.append(file1)    # file1 berada di dalam root
folder1.children.append(file2) # file2 berada di dalam folder1

# Menampilkan struktur file system
display_filesystem(root)


# ==================================================
# PENJELASAN PROGRAM
# ==================================================
# 1. Class Node digunakan untuk membuat objek file atau folder.
# 2. Setiap Node memiliki:
#    - name     : nama file atau folder.
#    - type     : jenis node ("file" atau "folder").
#    - children : daftar anak yang berada di dalam folder.
#
# 3. Fungsi display_filesystem() digunakan untuk menampilkan
#    struktur folder dan file dalam bentuk pohon (tree).
#
# 4. Fungsi bekerja secara rekursif, yaitu memanggil dirinya
#    sendiri untuk menampilkan seluruh isi folder sampai ke level
#    paling bawah.
#
# 5. Pada contoh:
#    - root adalah folder utama.
#    - folder1 berada di dalam root.
#    - file1.txt berada di dalam root.
#    - file2.txt berada di dalam folder1.
#
# 6. Output yang dihasilkan:
#
#    - root (folder)
#      - folder1 (folder)
#        - file2.txt (file)
#      - file1.txt (file)
#
# Program ini menunjukkan bagaimana struktur folder dan file
# pada sistem operasi dapat direpresentasikan menggunakan
# struktur data Tree (Pohon).
