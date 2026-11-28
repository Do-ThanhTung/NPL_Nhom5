# NPL_Nhom5

Phân loại cảm xúc văn bản tiếng Việt trên bộ dữ liệu UIT-VSMEC bằng notebook Jupyter.

## Yêu cầu

- Windows
- Python 3.12
- JupyterLab
- Kết nối Internet khi cần tải dữ liệu hoặc cài thư viện

## Cài đặt

Mở PowerShell tại thư mục dự án:

```powershell
cd C:\Users\shiva\Downloads\NPL_Nhom5
```

Môi trường ảo `venv` đã có trong dự án. Cài JupyterLab vào môi trường này:

```powershell
.\venv\Scripts\python.exe -m pip install jupyterlab
```

Nếu cần tạo lại môi trường ảo:

```powershell
py -3.12 -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install jupyterlab
```

## Chạy dự án

### Cách 1: Chạy bằng JupyterLab

Từ thư mục dự án:

```powershell
.\venv\Scripts\python.exe -m jupyterlab --no-browser
```

Sau đó mở URL do JupyterLab hiển thị trong terminal, ví dụ:

```text
http://127.0.0.1:8888/lab
```

Trong giao diện JupyterLab, mở:

```text
notebooks/NLP_BTL_UIT_VSMEC.ipynb
```

Chạy từng ô bằng `Shift + Enter` hoặc chạy toàn bộ bằng `Run > Run All Cells`.

### Cách 2: Chạy bằng VS Code

1. Mở thư mục dự án trong VS Code.
2. Cài extension **Python** và **Jupyter**.
3. Mở `notebooks/NLP_BTL_UIT_VSMEC.ipynb`.
4. Chọn kernel Python tại `venv\Scripts\python.exe`.
5. Chạy từng ô hoặc chọn **Run All**.

## Một số thư viện notebook có thể cần thêm

Tùy phần notebook được thực thi, có thể cần cài:

```powershell
.\venv\Scripts\python.exe -m pip install pandas numpy matplotlib seaborn scikit-learn datasets pyvi tensorflow
```

Nếu dự án được bổ sung tệp `requirements.txt`, nên cài tất cả phụ thuộc bằng:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```
