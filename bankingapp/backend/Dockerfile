FROM alpine/git AS source
ARG BRANCH=main
RUN git clone --depth 1 --branch ${BRANCH} https://github.com/mmenapace/SomeBankingApp.git /src

FROM python:3.12-slim
WORKDIR /app
COPY --from=source /src/backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --from=source /src/backend/ .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"] 
