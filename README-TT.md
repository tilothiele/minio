# KI Output nach dem Promt

'''
baue für dieses minio einen docker container
'''

Was gebaut wurde
Binary aus dem Quellcode (Commit 7aac2a2c5, Go 1.26.8, static, CGO off, 107 MB):

CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags "-s -w" -o local/build/minio .
Image: local/Dockerfile — Basis gcr.io/distroless/static-debian12, nur Binary + WORKDIR /, VOLUME /data, CMD ["server", "/data"].

Hinweis: Das offizielle MinIO-Entrypoint-Skript nutzt ich weggelassen, weil distroless kein /bin/sh hat — ENTRYPOINT zeigt direkt auf das Binary, das Verhalten ist identisch. Das Dockerfile im Repo-Wurzel ist der Release-Prozess (kopiert fertige Binaries), deshalb liegt der lokale Build in local/.

Test-Results
✅ /minio/health/live → HTTP 200
✅ minio --version → läuft im Container
✅ Web-Console liefert auf dem API-Port (aktuelle MinIO hat keinen separaten 9001er Console-Port)
Image: 158 MB total
Starten
'''
docker run -d --name minio -p 9000:9000 \
  -e MINIO_ROOT_USER=admin -e MINIO_ROOT_PASSWORD=changeme \
  -v ./data:/data minio-local:latest
'''
API: http://localhost:9000, Web-Console: http://localhost:9000/ (login mit admin/changeme).

Neu bauen nach Quellcode-Änderungen
'''
cd /work/projekte/ems/minio
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags "-s -w" -o local/build/minio .
docker build -f local/Dockerfile -t minio-local:latest .
'''

Die Version-String zeigt DEVELOPMENT.GOGET, weil ohne RELEASE-ldflag gebaut — normal bei einem lokalen Source-Build; 
bei Bedarf kann die Commit-Hash oder eine eigene Versionsnummer per 

'''
-ldflags "-X github.com/minio/minio/pkg/version.Version=... -X github.com/minio/minio/pkg/version.CommitID=..." eingetragen werden.
'''
