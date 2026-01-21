```mermaid
graph TB
    subgraph GitLab["🔷 GitLab CI/CD "]
        A["📝 Git Commit/Push<br/>nginx.conf<br/>sites-available/"]
        B["⚡ Pipeline Trigger<br/>.gitlab-ci.yml"]
        C["🔨 Build Stage<br/>✓ Validar configuraciones<br/>✓ Lint YAML"]
        D["🧪 Test Stage<br/>✓ nginx -t<br/>✓ Syntax check"]
    end

    subgraph Deploy["🚀 Deploy Stage - Jobs Paralelos"]
        E["📦 Job: deploy-node<br/>🏷️ tags: [node*]"]
        F["📦 Job: deploy-lab<br/>🏷️ tags: [lab*]"]
        G["📦 Job: deploy-x<br/>🏷️ tags: [x*]"]
    end

    subgraph RunnersR1["⚙️ GitLab Runner Infrastructure (Node01)"]
        R1["🤖 Runner Shell/Docker<br/>🔑 SSH Keys configuradas<br/>📡 Acceso a red OnPremise"]
    end

    subgraph RunnersR2["⚙️ GitLab Runner Infrastructure (Node02)"]
        R2["🤖 Runner Shell/Docker<br/>🔑 SSH Keys configuradas<br/>📡 Acceso a red OnPremise"]
    end

    subgraph NodeServers["🟢 Cluster NODE - Producción"]
        N1["🖥️ node01<br/>IP: 10.0.1.1<br/>📄 Config A<br/>🌐 nginx:80,443"]
        N2["🖥️ node02<br/>IP: 10.0.1.2<br/>📄 Config A<br/>🌐 nginx:80,443"]
    end

    subgraph LabServers["🟠 Cluster LAB - Desarrollo"]
        L1["🖥️ lab01<br/>IP: 10.0.2.1<br/>📄 Config B<br/>🌐 nginx:8080"]
        L2["🖥️ lab02<br/>IP: 10.0.2.2<br/>📄 Config B<br/>🌐 nginx:8080"]
    end

    subgraph XServers["🔴 Cluster X - Testing"]
        X1["🖥️ x01<br/>IP: 10.0.3.1<br/>📄 Config C<br/>🌐 nginx:9090"]
        X2["🖥️ x02<br/>IP: 10.0.3.2<br/>📄 Config C<br/>🌐 nginx:9090"]
    end

    subgraph Actions["📋 Secuencia de Despliegue"]
        A1["1️⃣ 📂 Backup config anterior<br/>2️⃣ 📥 rsync/scp nueva config<br/>3️⃣ ✅ nginx -t validar<br/>4️⃣ 🔄 systemctl reload nginx<br/>5️⃣ 📊 Health check"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G

    E --> R1
    F --> R1
    G --> R1

    E --> R2
    F --> R2
    G --> R2

    R1 -->|"🔐 SSH + Ansible"| N1
    R1 -->|"🔐 SSH + Ansible"| N2
    R2 -->|"🔐 SSH + Ansible"| L1
    R2 -->|"🔐 SSH + Ansible"| L2
    R2 -->|"🔐 SSH + Ansible"| X1
    R2 -->|"🔐 SSH + Ansible"| X2

    N1 -.->|"ejecuta"| A1
    L1 -.->|"ejecuta"| A1
    X1 -.->|"ejecuta"| A1

    style GitLab fill:#fc6d26,stroke:#e64a19,stroke-width:3px,color:#fff
    style Deploy fill:#6e49cb,stroke:#5e35b1,stroke-width:3px,color:#fff
    style NodeServers fill:#2e7d32,stroke:#1b5e20,stroke-width:3px,color:#fff
    style LabServers fill:#f57c00,stroke:#e65100,stroke-width:3px,color:#fff
    style XServers fill:#c62828,stroke:#b71c1c,stroke-width:3px,color:#fff
    style Actions fill:#1565c0,stroke:#0d47a1,stroke-width:3px,color:#fff

    style A fill:#fff3e0,stroke:#ff6f00,stroke-width:2px
    style B fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px

    style E fill:#ede7f6,stroke:#5e35b1,stroke-width:2px
    style F fill:#ede7f6,stroke:#5e35b1,stroke-width:2px
    style G fill:#ede7f6,stroke:#5e35b1,stroke-width:2px

    style R1 fill:#e0f2f1,stroke:#00897b,stroke-width:2px

    style N1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style N2 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style L1 fill:#ffe0b2,stroke:#f57c00,stroke-width:2px
    style L2 fill:#ffe0b2,stroke:#f57c00,stroke-width:2px
    style X1 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style X2 fill:#ffcdd2,stroke:#c62828,stroke-width:2px

    style A1 fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
```
