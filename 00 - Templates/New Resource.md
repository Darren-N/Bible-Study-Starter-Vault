---
Tags: "<% tp.system.suggester(["Book", "PDF", "Article", "Other"], ["#resource/book", "#resource/pdf", "#resource/article", "#resource"]) %>"
Links:
Author:
ISBN:
Started:
Finished:
Rating:
Status: <% tp.system.suggester(["🔴 - Unread", "🟡 - In Progress", "🟢 - Complete", "🟠 - Revisit"], ["🔴", "🟡", "🟢", "🟠"]) %>
---
<% tp.file.move("03 - Resources/" + tp.file.title) %>
