# Business Case Analysis OS

Một skill cho Claude, dùng nguyên văn **Prompt tổng phân tích Business Case v3**. Skill mặc định đi qua bốn phần **Hiểu đề → Phân tích → Bàn giao → Flow slide**. Dùng yêu cầu `Giải đủ, gồm khuyến nghị` khi bạn muốn Claude tiếp tục sang phần giải pháp.

Nội dung gốc nằm trong [SKILL.md](plugins/business-case-analysis/skills/analyze-case/SKILL.md). Cả hai gói cài đặt lấy nội dung từ tệp này.

## Cài skill trên Claude web hoặc Desktop

1. Tải [business-case-analysis-skill.zip](downloads/business-case-analysis-skill.zip?raw=true).
2. Mở **Customize → Skills**, chọn **Add → Upload a skill**, rồi chọn trực tiếp tệp ZIP.
3. Bật skill **analyze-case** và gửi đề cùng dữ liệu trong một cuộc trò chuyện.

[Hướng dẫn tạo và đóng gói skill của Anthropic](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

## Cài plugin từ GitHub trên Claude Code

Chạy lần lượt trong một phiên Claude Code.

```text
/plugin marketplace add tsanglework-byte/business-case-analysis-os
/plugin install business-case-analysis@business-case-analysis-os
```

Sau khi cài, gọi `/business-case-analysis:analyze-case` và gửi đề cùng dữ liệu. Gõ `/reload-plugins` nếu cần tải lại plugin trong phiên đang mở.

[Hướng dẫn marketplace và cách cài plugin của Anthropic](https://code.claude.com/docs/en/plugin-marketplaces)

## Cài plugin trên Claude Cowork

1. Tải [business-case-analysis-plugin.zip](downloads/business-case-analysis-plugin.zip?raw=true).
2. Trong tab **Cowork**, mở **Customize → Plugins** và chọn mục tải plugin lên để dùng tệp ZIP này.
3. Mở một tác vụ Cowork và chọn skill **analyze-case** trong plugin **business-case-analysis**.

[Hướng dẫn dùng plugin trong Claude và Cowork của Anthropic](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
