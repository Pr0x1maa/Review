# 使用官方轻量级 Python 镜像
FROM python:3.9-slim

# 设置工作目录
WORKDIR /app

# 安装 Flask
RUN pip install flask

# 创建 uploads 目录（题目逻辑需要写入这里）
RUN mkdir -p /app/uploads

# 复制题目文件到镜像中
# 注意：main.py 里硬编码了 /app/runner.py 和 /flag，位置不能变
COPY main.py /app/main.py
COPY runner.py /app/runner.py
COPY flag /flag

# 暴露 Flask 端口
EXPOSE 5000

# 启动应用
CMD ["python", "main.py"]