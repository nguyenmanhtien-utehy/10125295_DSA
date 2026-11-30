# Bài tập CTDL&GT – 211131
- Họ tên: Nguyễn Mạnh Tiến
- MSV: 10125295
- Lớp: 10125N.1

| Buổi | Nội dung | Thư mục | Trạng thái |
|---|---|---|---|
| 01 | Đệ quy | Buoi01_DeQuy | Đã nộp |
| 02 | Danh sách | Buoi02_DanhSach | Đã nộp |
| 03 | Stack và Queue | Buoi03_Stack_Queue | Đã nộp |
| 04 | Cây | Buoi04_Cay | Đã nộp |
| 05 | Sắp xếp | Buoi05_SapXep | Đã nộp |
| 06 | Tìm kiếm | Buoi06_TimKiem | Chưa nộp |
| BTL | Bài tập lớn | BaiTapLon | Chưa nộp |


      BÀI TẬP THẦY GIAO
Các em làm bài này viết vào file readme với nội dung:
Xác định input/output
Xác định giải thuật
Viết mã giả
Viết demo cho 1 array ít nhất 5 phần tử.
Viết mã chạy được chương trình
Trình bày bằng ngôn ngữ tự nhiên (Tránh dùng AI để giải quyết)




class Solution {
public:
    // Hàm trộn 2 đoạn đã sắp xếp: [left..mid] và [mid+1..right]
    void tronMang(vector<int>& nums, int left, int mid, int right) {
        vector<int> mangTam; // Tạo mảng tạm để chứa các số sau khi trộn

        int i = left;     // Con trỏ chạy ở nửa bên trái
        int j = mid + 1;  // Con trỏ chạy ở nửa bên phải

        // So sánh từng phần tử của 2 nửa, số nhỏ hơn đưa vào mangTam trước
        while (i <= mid && j <= right) {
            if (nums[i] <= nums[j]) {
                mangTam.push_back(nums[i]);
                i++;
            } else {
                mangTam.push_back(nums[j]);
                j++;
            }
        }

        // Nếu nửa trái vẫn còn số dư thì nhét hết vào mangTam
        while (i <= mid) {
            mangTam.push_back(nums[i]);
            i++;
        }

        // Nếu nửa phải vẫn còn số dư thì nhét hết vào mangTam
        while (j <= right) {
            mangTam.push_back(nums[j]);
            j++;
        }

        // Chép ngược kết quả từ mangTam về lại mảng nums ban đầu
        for (int k = 0; k < (int)mangTam.size(); k++) {
            nums[left + k] = mangTam[k];
        }
    }

    // Hàm chia nhỏ mảng rồi gọi hàm trộn
    void sapXepTron(vector<int>& nums, int left, int right) {
        // Điều kiện dừng: đoạn chỉ có 0 hoặc 1 phần tử thì không cần chia nữa
        if (left >= right) {
            return;
        }

        int mid = (left + right) / 2; // Tìm vị trí giữa

        sapXepTron(nums, left, mid);      // Sắp xếp nửa trái
        sapXepTron(nums, mid + 1, right); // Sắp xếp nửa phải
        tronMang(nums, left, mid, right); // Trộn 2 nửa lại
    }

    vector<int> sortArray(vector<int>& nums) {
        sapXepTron(nums, 0, (int)nums.size() - 1);
        return nums;
    }
};
