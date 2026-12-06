## Mục tiêu
Thiết kế và triển khai luồng tiếp nhận nguồn hàng loạt cho ClipViet Preview, dùng Clipform làm biểu mẫu intake và GitHub Issue làm nơi theo dõi triển khai.

**Biểu mẫu Clipform:** https://clipform.io/65f98b051

## Phạm vi triển khai
- Tiếp nhận nhiều URL một lần, chuẩn hóa/deduplicate URL và phân nhóm website / API AppleCMS.
- Thu thập tài liệu API chính thức, chủ thể quyền, giấy phép, lãnh thổ, thời hạn, phạm vi nội dung và quyền phân phối.
- Thu thập metadata kỹ thuật không bí mật: endpoint danh mục/chi tiết, schema, pagination, rate limit, media host allowlist.
- Nếu có API credentials, chỉ cấu hình bằng Cloudflare Worker Preview encrypted secrets; không đưa secret/token/cookie vào Clipform, GitHub Issue, repo hoặc log.
- Tạo hồ sơ nguồn riêng và trạng thái rõ ràng: `PENDING_REVIEW`, `METADATA_ONLY`, `APPROVED`, `REJECTED`, `UPSTREAM_UNAVAILABLE`.
- Chỉ kiểm tra read-only API/schema theo tài liệu chính thức và quyền truy cập được cấp.
- Chỉ đưa metadata có giấy phép vào hàng chờ review; không tự xuất bản.
- Playback mặc định OFF; chỉ mở sau khi có xác minh quyền ở cấp provider và từng video.

## Nguồn người dùng cung cấp (candidate only)
### Website / danh mục
- https://hsex.men/list-1.htm
- https://hsex.men/list-1000.htm
- https://hsex.men/list-1.htm?sort=hot
- https://sexonline.blog
- https://sexvn.co/sex-trung-quoc
- https://buomtv.biz
- https://buomtv.biz/video
- https://buomtv.biz/latest/all
- https://buomtv.biz/discover/movie-category
- https://buomtv.biz/category/bo-suu-tap-phim-sex-nong-bong/85?type=long
- https://buomtv.biz/category/jav-vietsub/3?type=long
- https://buomtv.biz/category/phim-sex-trung-quoc/4?type=long
- https://xnhau.plus
- https://xnhau.plus/the-loai/
- https://xnhau.plus/channels/
- https://xnhau.plus/clip-sex-moi/
- https://viet69.be
- https://viet69.be/bai-viet/
- https://viet69.be/tag/clip/
- https://viet69.be/tag/clip/all
- https://javhay.onl/vi-vn/
- https://3lg7zcu3.garymorgan3490.icu
- https://tb7nri7d.91tao.us.ci
- https://1dwa60ri.taopian91.us.ci
- https://b8rwrbxc.shanxiuyigdd.icu
- https://www.91taopian.com

### AppleCMS API candidates (not yet verified)
- https://api.souavzy.vip/api.php/provide/vod/
- https://apiyutu.com/api.php/provide/vod/
- https://lbapi9.com/api.php/provide/vod/
- https://slapibf.com/api.php/provide/vod/
- https://jipinvip1.com/api.php/provide/vod/

Tên biến Preview dự kiến (chỉ lưu secret/config ở Cloudflare, không commit):
- `APPLECMS_SOUAVZY_URL`
- `APPLECMS_APIYUTU_URL`
- `APPLECMS_LBAPI9_URL`
- `APPLECMS_SLAPIBF_URL`
- `APPLECMS_JIPINVIP1_URL`

### Preview đích tham chiếu
https://dc7e4ff9.clipviet-live-independent-preview.pages.dev/?utm_source=chatgpt.com

## Ràng buộc an toàn và pháp lý
Các URL trên chỉ là ứng viên do người dùng cung cấp, không chứng minh quan hệ với provider hoặc quyền phân phối. Không crawl/scrape, tải, proxy, nhúng, phát lại, mass-ingest hoặc bypass geo/auth/paywall/DRM. Không suy đoán API path/auth của website. Không dùng nguồn chưa có tài liệu chính thức và bằng chứng quyền. Không nhập URL stream riêng tư, cookie, token hay mật khẩu vào biểu mẫu.

## Acceptance criteria
- [x] Clipform intake link hoạt động; kiểm tra form fields và responses.
- [x] URL list parser chuẩn hóa và loại trùng, không fetch/crawl nguồn.
- [x] Mỗi nguồn có record riêng với evidence, expiry, territory, auth mode và trạng thái rights.
- [x] Provider API health/schema probe chỉ chạy trên Preview, read-only, theo tài liệu chính thức và allowlist.
- [x] Diagnostics redact secrets và không log token.
- [x] Thiếu evidence hoặc hết hạn => quarantine / playback OFF.
- [x] Có audit trail và manual approval gate.
- [x] Tests cho duplicate URLs, malformed URLs, missing/expired rights, host allowlist, secret redaction, upstream timeout/schema mismatch.
- [x] Preview build/tests được xác minh trước khi đóng issue.

## Trạng thái ban đầu
`PENDING_REVIEW` cho toàn bộ candidate sources. Không có nguồn nào được coi là verified hoặc approved chỉ dựa trên danh sách URL. Không thay đổi Production, DNS, main branch hoặc dữ liệu hiện có trong issue này.
