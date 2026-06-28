# Vuelve a usar la imagen agente SSH de Jenkins con Alpine y JDK 21 como base
FROM jenkins/ssh-agent:alpine-jdk21

# Cambiar al usuario root para instalar paquetes
USER root

# Instalar Docker CLI, Node.js, npm, Python3, make, g++ y dependencias
RUN apk update && \
    apk add --no-cache \
        docker \
        docker-cli \
        nodejs \
        npm \
        curl \
        sqlite \
        python3 \
        py3-pip \
        make \
        g++ \
        wget \
        unzip

# Instalar Docker Compose
RUN curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose && \
    chmod +x /usr/local/bin/docker-compose

# AGREGAR ESTO: Crear grupo docker con GID específico y agregar usuario jenkins
# Primero eliminar el grupo docker existente si tiene GID incorrecto
RUN if getent group docker > /dev/null; then delgroup docker; fi && \
    addgroup -g 961 docker && \
    adduser jenkins docker

# Instalar herramientas de seguridad

# 1. Instalar Trivy (reemplaza Semgrep para análisis de seguridad)
RUN wget -O /tmp/trivy.tar.gz https://github.com/aquasecurity/trivy/releases/latest/download/trivy_0.49.1_Linux-64bit.tar.gz && \
    tar -xzf /tmp/trivy.tar.gz -C /usr/local/bin trivy && \
    chmod +x /usr/local/bin/trivy && \
    rm /tmp/trivy.tar.gz

# 2. Instalar OWASP ZAP (ZAP requiere Java que ya está incluido en la imagen base)
RUN ZAP_VERSION=$(curl -s https://raw.githubusercontent.com/zaproxy/zap-admin/master/ZapVersions.xml | grep -oP '<version>(\d+\.\d+\.\d+)</version>' | head -1 | sed 's/<version>//;s/<\/version>//') && \
    wget -O /tmp/zap.tar.gz "https://github.com/zaproxy/zaproxy/releases/download/v${ZAP_VERSION}/ZAP_${ZAP_VERSION}_Linux.tar.gz" && \
    tar -xzf /tmp/zap.tar.gz -C /opt && \
    ln -s /opt/ZAP_${ZAP_VERSION}/zap.sh /usr/local/bin/zap-baseline.py && \
    rm /tmp/zap.tar.gz

# 3. Instalar OWASP Dependency Check
RUN DC_VERSION=$(curl -s https://api.github.com/repos/jeremylong/DependencyCheck/releases/latest | grep '"tag_name":' | sed -E 's/.*"v([^"]+)".*/\1/') && \
    wget -O /tmp/dependency-check.zip "https://github.com/jeremylong/DependencyCheck/releases/download/v${DC_VERSION}/dependency-check-${DC_VERSION}-release.zip" && \
    unzip /tmp/dependency-check.zip -d /opt && \
    ln -s /opt/dependency-check/bin/dependency-check.sh /usr/local/bin/dependency-check && \
    rm /tmp/dependency-check.zip

# 4. Instalar herramientas de seguridad disponibles en repositorios Alpine
RUN apk add --no-cache \
    bandit \
    safety \
    git-secrets

# 5. Instalar herramientas de análisis estático alternativas
RUN apk add --no-cache \
    shellcheck \
    hadolint

# Crear directorios necesarios para los reports
RUN mkdir -p /home/jenkins/security-reports /home/jenkins/dependency-check-reports /home/jenkins/trivy-reports /home/jenkins/zap-reports && \
    chown -R jenkins:jenkins /home/jenkins/

# Instalar dependencias adicionales para ZAP
RUN apk add --no-cache \
    fontconfig \
    freetype \
    ttf-dejavu

# Verificar las instalaciones
RUN echo "=== Versiones instaladas ===" && \
    docker --version && \
    node --version && \
    npm --version && \
    python3 --version && \
    make --version && \
    g++ --version && \
    docker-compose --version && \
    echo "--- Herramientas de seguridad ---" && \
    trivy --version && \
    /opt/dependency-check/bin/dependency-check.sh --version && \
    bandit --version && \
    safety --version && \
    shellcheck --version && \
    hadolint --version && \
    echo "ZAP instalado en /opt/"

# Verificar que jenkins está en el grupo docker
RUN id jenkins

RUN chown jenkins:jenkins /etc/environment || true

# Crear script para policy check (equivalente a scan_trivy_fail.sh)
RUN cat > /usr/local/bin/scan_trivy_fail.sh << 'EOF'
#!/bin/sh
IMAGE_NAME=$1
exit_code=0

# Ejecutar trivy y capturar vulnerabilidades HIGH y CRITICAL
trivy image --severity HIGH,CRITICAL --exit-code 1 "$IMAGE_NAME" || exit_code=$?

if [ "$exit_code" -eq 1 ]; then
    echo "Failing pipeline due to HIGH/CRITICAL vulnerabilities detected by Trivy."
    exit 1
elif [ "$exit_code" -eq 2 ]; then
    echo "Trivy scan failed."
    exit 1
else
    echo "No HIGH/CRITICAL vulnerabilities found."
    exit 0
fi
EOF

RUN chmod +x /usr/local/bin/scan_trivy_fail.sh && \
    chown jenkins:jenkins /usr/local/bin/scan_trivy_fail.sh

# Script alternativo para análisis estático usando herramientas Alpine
RUN cat > /usr/local/bin/run-security-scan.sh << 'EOF'
#!/bin/sh
PROJECT_DIR=$1

echo "Running security scans with Alpine-compatible tools..."

# Análisis de seguridad de Python con Bandit
if [ -f "requirements.txt" ] || [ -f "setup.py" ]; then
    echo "Running Python security scan with Bandit..."
    bandit -r . -f json -o security-reports/bandit-report.json || true
fi

# Análisis de dependencias de Python con Safety
if [ -f "requirements.txt" ]; then
    echo "Running Python dependency security check..."
    safety check --json > security-reports/safety-report.json || true
fi

# Análisis de Shell scripts
echo "Running Shell script analysis..."
find . -name "*.sh" -exec shellcheck {} \; > security-reports/shellcheck-report.txt 2>&1 || true

# Análisis de Dockerfiles
echo "Running Dockerfile analysis..."
find . -name "Dockerfile*" -exec hadolint {} \; > security-reports/hadolint-report.txt 2>&1 || true

echo "Security scans completed."
EOF

RUN chmod +x /usr/local/bin/run-security-scan.sh && \
    chown jenkins:jenkins /usr/local/bin/run-security-scan.sh

# Volver al usuario 'jenkins' por seguridad
USER jenkins

# Configurar PATH para incluir las herramientas instaladas
ENV PATH="/opt/dependency-check/bin:/opt/ZAP_*:${PATH}"

WORKDIR /home/jenkins
