Welcome to the PixelRAG wiki!
[R2AI_Share] PixelRAG: Nguồn mở RAG đang trending có thể khiến Text RAG trở nên lỗi thời
Phần lớn hệ thống RAG hiện nay đều hoạt động theo cách giống nhau:
Website → Parse HTML → Trích xuất text → Chunk → Embedding → Retrieval
Vấn đề là quá trình này thường làm mất rất nhiều thông tin quan trọng như bảng biểu, infographic, biểu đồ, công thức toán học, bố cục trang và các tín hiệu trực quan mà con người nhìn thấy ngay lập tức.
PixelRAG xuất hiện với một ý tưởng hoàn toàn khác:
Thay vì phân tích HTML, PixelRAG render toàn bộ website, PDF hoặc tài liệu thành các ảnh chụp màn hình, sau đó embedding trực tiếp từ hình ảnh và thực hiện retrieval trên dữ liệu thị giác.
Một số điểm nổi bật:
• Cải thiện độ chính xác retrieval lên tới 18.1% so với Text RAG truyền thống.
• Hỗ trợ truy vấn bằng cả văn bản và hình ảnh.
• Giữ nguyên layout, bảng biểu, sơ đồ và infographic.
• Giảm đáng kể lượng token phải gửi cho mô hình.
• Index sẵn toàn bộ Wikipedia với hàng chục triệu screenshot tiles.
• Tích hợp với Claude Code thông qua plugin PixelBrowse.
• Hỗ trợ website, PDF, tài liệu nội bộ và knowledge base doanh nghiệp.
Kiến trúc hoạt động khá đơn giản:
Render trang → Chia thành các screenshot tiles → Vision Embedding → FAISS Index → Retrieval → VLM trả lời
Điều thú vị là PixelRAG không cố gắng “dịch” trang web thành text trước khi tìm kiếm. Nó để AI nhìn dữ liệu giống như cách con người nhìn màn hình.
Nhờ vậy các tác vụ như:
• Hỏi đáp tài liệu có nhiều bảng biểu.
• Phân tích báo cáo tài chính.
• Tìm kiếm trong PDF khoa học.
• Xây dựng AI Agent duyệt web.
• Knowledge Base nội bộ doanh nghiệp.
đều có thể đạt kết quả tốt hơn đáng kể so với pipeline RAG truyền thống.