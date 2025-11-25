# FROM python:3.11-alpine
# WORKDIR /app
# COPY app.py .
# COPY student.json .
# RUN pip install --no-cache-dir flask requests python-jose mysql-connector-python
# # Bổ sung yêu cầu nâng cao cho task 3: Đọc dữ liệu thật từ db 
# EXPOSE 8081
# CMD ["python","app.py"]

FROM python:3.11-slim

WORKDIR /app

COPY app.py .
COPY student.json .

RUN pip install --no-cache-dir flask requests python-jose mysql-connector-python

EXPOSE 8081
CMD ["python", "app.py"]
