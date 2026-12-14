
# ==========================================
# 1. 安裝 ChromaDB
# ==========================================
!pip install -q chromadb

# ==========================================
# 2. 匯入套件
# ==========================================
import chromadb

# ==========================================
# 3. 建立或載入向量資料庫
# ==========================================
client = chromadb.PersistentClient(path="./chroma_db")

# 建立或取得集合
collection = client.get_or_create_collection(
    name="my_notes"
)

# ==========================================
# 4. 寫入範例文件
# ==========================================
collection.upsert(
    ids=["doc1", "doc2", "doc3", "doc4"],
    documents=[
        "Python 適合用來快速開發 AI 與資料分析應用",
        "向量資料庫可以根據語意相似性找出相關資料",
        "煮咖啡時水溫控制在 90 到 96 度之間較佳",
        "今天不適合去海邊"
    ],
    metadatas=[
        {"category": "tech"},
        {"category": "ai"},
        {"category": "life"},
        {"category": "weather"}
    ]
)

print("================================")
print("   ChromaDB 智慧問答系統")
print("================================")
print("資料庫建立完成！")
print("請輸入問題開始查詢，輸入 exit 結束。")

# ==========================================
# 5. 設定距離門檻
# ==========================================
threshold = 1.0

# ==========================================
# 6. 使用者互動問答
# ==========================================
while True:

    # 讓使用者輸入問題
    question = input("\n請輸入你的問題：")

    # 輸入 exit 結束程式
    if question.strip().lower() == "exit":
        print("\n感謝使用 ChromaDB 智慧問答系統！")
        break

    # 避免使用者輸入空白
    if not question.strip():
        print("請輸入有效的問題！")
        continue

    # ======================================
    # 7. 使用 ChromaDB 進行語意搜尋
    # ======================================
    results = collection.query(
        query_texts=[question],
        n_results=2,
        include=["documents", "distances", "metadatas"]
    )

    found = False

    print("\n========== 搜尋結果 ==========")

    # ======================================
    # 8. 判斷搜尋結果是否符合距離門檻
    # ======================================
    for doc, dist, metadata in zip(
        results["documents"][0],
        results["distances"][0],
        results["metadatas"][0]
    ):

        if dist < threshold:

            print(f"✅ 找到相關內容：{doc}")
            print(f"   分類：{metadata['category']}")
            print(f"   距離：{dist:.4f}")

            found = True

        else:

            print(f"❌ 距離過遠，已過濾：{doc}")
            print(f"   距離：{dist:.4f}")

    # ======================================
    # 9. 沒有找到相關資料
    # ======================================
    if not found:

        print("\n💡 系統提示：")
        print("資料庫中沒有與此問題相關的資料。")

    print("==============================")
