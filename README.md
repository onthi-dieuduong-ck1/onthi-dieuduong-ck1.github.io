# Ôn Thi Điều Dưỡng CK1

Web trắc nghiệm tĩnh chạy trên **GitHub Pages** (`https://onthi-dieuduong-ck1.github.io/`), không cần database.

## Cấu trúc thư mục
```text
├── index.html          # Giao diện chính
├── data/
│   ├── decks.json      # Mục lục tất cả bộ đề
│   ├── de_550.json     # 50 câu Cộng đồng & Tâm thần
│   └── de_679.json     # 50 câu Hồi sức tích cực người lớn
└── images/             # Thư mục để ảnh (nếu có câu hỏi/đáp án dạng hình)
```

## Cách thêm bộ đề mới
1. Upload file JSON đề mới vào thư mục `data/` (ví dụ `data/de_moi.json`).
2. Thêm 1 mục tương ứng vào `data/decks.json` rồi Commit.

## Cách thêm hình ảnh vào câu hỏi hoặc đáp án
- **Ảnh câu hỏi:** Thêm `"image": "images/ten-anh.png"` vào object câu hỏi.
- **Ảnh đáp án:** Đổi phần tử trong `"options"` thành `{ "label": "Chú thích", "image": "images/hinh-a.png" }`.
