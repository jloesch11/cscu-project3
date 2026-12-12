# build stage
FROM golang:1.22-alpine AS build
WORKDIR /src

COPY . ./
# static binary so it runs without libc
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/go-api .

# runtime stage
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/go-api /go-api

EXPOSE 9090
ENTRYPOINT ["/go-api"]
