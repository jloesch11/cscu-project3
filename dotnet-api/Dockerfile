# build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# restore first so dependencies are cached
COPY dotnet-api.csproj ./
RUN dotnet restore

COPY . ./
RUN dotnet publish -c Release -o /app/publish

# runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish ./

# run as built-in non-root user
USER $APP_UID

EXPOSE 8080
ENTRYPOINT ["dotnet", "dotnet-api.dll"]
