<h1 align="center">☁️ CloudNova — Endurecimiento de Seguridad en la Nube (AWS)</h1>

<p align="center">
  <b>De una arquitectura insegura por defecto a un modelo Zero Trust / defensa en profundidad.</b><br>
  Del "antes" al "después", medido con evidencia — la puntuación de <b>AWS Security Hub pasó de 35 % a 82 %</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/Zero%20Trust-NIST%20SP%20800--207-0a84ff?style=flat"/>
  <img src="https://img.shields.io/badge/CSPM-Prowler%20%7C%20Security%20Hub-E4002B?style=flat"/>
  <img src="https://img.shields.io/badge/DAST-OWASP%20ZAP-6b2fbb?style=flat"/>
  <img src="https://img.shields.io/badge/NIST%20%C2%B7%20CIS%20%C2%B7%20ISO%2027001-mapeado-3fb950?style=flat"/>
</p>

---

## 🎯 Resumen

Propuesta integral de seguridad para **CloudNova**, una startup (ficticia) de **facturación electrónica B2B** en AWS. Partiendo de una cuenta insegura por defecto, se diagnostica con **cinco técnicas complementarias**, se diseña una **arquitectura Zero Trust** y se aplica un **endurecimiento por capas**, midiendo el impacto con las mismas pruebas antes y después. **Security Hub pasó de 35 % a 82 %.**

## 🧱 Escenario y stack

- Portal web + API REST de facturación electrónica para pymes, emulado con **OWASP Juice Shop** (vulnerable por diseño) sobre Docker / Amazon Linux 2023.
- **Stack AWS:** VPC · EC2 · RDS PostgreSQL · S3 · KMS · Secrets Manager · ALB · AWS WAF · CloudTrail · GuardDuty · AWS Config · Security Hub.
- Pruebas desde un **Kali Linux propio**, únicamente contra recursos del laboratorio (AWS Learner Lab).

## 🔴 Línea base (antes): insegura por defecto

- **SSH (22) abierto** a `0.0.0.0/0`.
- **Secreto de BD en texto plano** en el *user data* de la EC2.
- **Inyección SQL** en el portal (`SQLITE_ERROR`).
- **Config débil:** IMDSv1, EBS sin cifrar, S3 sin Block Public Access.

### Diagnóstico — cinco técnicas, cinco hallazgos

| Herramienta | Resultado principal |
|-------------|---------------------|
| **Nmap 7.99** | 22/tcp (OpenSSH 9.9) y 3000/tcp abiertos a internet |
| **Cliente SSH** | acceso exitoso desde internet con la clave del servidor |
| **OWASP ZAP 2.17** (DAST) | 11 tipos de alerta; 1 alta (inyección SQL) |
| **Prowler 5.22** (CSPM) | 35 controles fallidos; 10 hallazgos altos |
| **Security Hub CSPM** | 35 % (FSBP 38 %, CIS v5.0.0 25 %) |

> Ninguna herramienta ve todo: Prowler no reportó el puerto 22 abierto, que sí confirmaron Nmap y SSH. La combinación es la que da cobertura.

## 🛡️ Arquitectura objetivo (Zero Trust)

Una sola entrada pública; el resto aislado:

- **Subred pública:** ALB + **AWS WAF** (inspección en capa 7).
- **Subred privada — aplicación:** EC2 con Docker, **rol IAM**, **sin SSH**, **IMDSv2**.
- **Subred privada — datos:** RDS PostgreSQL **cifrada con KMS**, sin acceso público.
- Administración por **Session Manager** (sin SSH). Backups RDS + snapshots EBS.

## 🧱 Defensa en profundidad (por capas)

**Identidad** (IMDSv2, Session Manager, MFA) · **Red** (subredes privadas, SG mínimos, sin SSH) · **Aplicación** (ALB + WAF, cabeceras de seguridad) · **Datos y secretos** (KMS, Secrets Manager, S3 BPA) · **Detección** (CloudTrail, GuardDuty, Config, Security Hub) · **Respuesta** (backups, snapshots, plan de respuesta).

## 📏 Estándares de referencia

`NIST CSF 2.0` · `ISO/IEC 27001:2022` · `CIS Controls v8` · `OWASP Top 10:2021` · `Zero Trust (NIST SP 800-207)` · `AWS Well-Architected`.

## ✅ Resultados — mismas pruebas, antes y después

| Prueba | Antes | Después |
|--------|-------|---------|
| Nmap a la EC2 | 22 y 3000 abiertos | **todo filtrado** |
| Acceso directo al 3000 | HTTP 200 | **bloqueado (timeout)** |
| Acceso SSH | login exitoso | **connection timed out** |
| Inyección SQL clásica | llega a la app (error SQL) | **HTTP 403 (WAF)** |
| Hallazgos altos de Prowler | 10 | **6 (4 cerrados)** |
| **Security Hub** | **35 %** | **82 %** |

> El WAF bloquea la inyección clásica, pero una variante de dos caracteres aún llega al backend: **el WAF mitiga, no reemplaza corregir el código** (riesgo residual R2).

## 🧠 Habilidades demostradas

Seguridad en la nube (AWS) · arquitectura **Zero Trust** y defensa en profundidad · **CSPM** (Prowler, Security Hub) · **DAST** (OWASP ZAP) · hardening de IAM / red / datos (IMDSv2, Session Manager, KMS, Secrets Manager, S3 BPA, WAF) · mapeo a **NIST / CIS / ISO / OWASP** · metodología de validación **antes/después** con evidencia.

## 🛠️ Stack

`AWS` (VPC, EC2, RDS, S3, KMS, Secrets Manager, ALB, WAF, CloudTrail, GuardDuty, Config, Security Hub) · `Docker` · `OWASP Juice Shop` · `Nmap` · `OWASP ZAP` · `Prowler` · `Kali Linux`

## 👥 Equipo

Trabajo final en equipo (Grupo 4): **Iam Salvador Cordova Peña**, **Luisa Valentina Ramos Salas** y **Joel Solórzano** ([uranio540](https://github.com/URANIO540)).

## 📄 Documentación

La presentación completa — diagnóstico, arquitectura objetivo, endurecimiento y las evidencias del Anexo D — está disponible en [**este PDF**](./UPC-PRE-202620-1ACB0025-7629-PRESENTACION-TB2-Grupo4-AnexoD.pptx.pdf).

## ⚠️ Aviso

**CloudNova es ficticia; no hay datos reales.** Todas las pruebas se ejecutaron en una cuenta propia de AWS Learner Lab, con fines **educativos**. Atacar sistemas sin permiso explícito es **ilegal**.

---

<p align="center">Publicado por <a href="https://github.com/URANIO540">uranio540</a> ☢️</p>
