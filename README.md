# program8-notes
Got it — here is your **complete, clean, exam-ready reference** with
✔ ALL steps
✔ ALL commands
✔ EXACT order
✔ CLEAR separation (CMD / Jenkins / WSL)

👉 You can **directly follow this during exam** — nothing missing.

---

# 📘 **PROGRAM 8 — CI/CD USING JENKINS + ANSIBLE (FULL REFERENCE)**

---

# 🎯 AIM

To build a CI/CD pipeline where **Jenkins builds a Maven project and Ansible deploys the generated artifact**.

---

# 🧠 FLOW (REMEMBER THIS)

```text
Windows (CMD + Jenkins) → Build JAR
WSL (Linux + Ansible) → Deploy JAR
```

---

# 🟦 PART 1 — WINDOWS (COMMAND PROMPT)

👉 Open **Command Prompt**

---

## 🔹 Step 1 — Go to user directory

```bat
cd %USERPROFILE%
```

---

## 🔹 Step 2 — Create project folder

```bat
mkdir student-app
cd student-app
```

---

## 🔹 Step 3 — Generate Maven project

```bat
mvn archetype:generate -DgroupId=com.example -DartifactId=student-app -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

✔ Expected:

```text
BUILD SUCCESS
```

---

## 🔹 Step 4 — Enter project

```bat
cd student-app
```

---

## 🔹 Step 5 — Build project manually (test)

```bat
mvn clean package
```

✔ Expected:

```text
BUILD SUCCESS
```

---

## 🔹 Step 6 — Verify JAR

```bat
dir target
```

✔ Output:

```text
student-app-1.0-SNAPSHOT.jar
```

---

# 🟦 PART 2 — JENKINS (BROWSER)

👉 Open:

```text
http://localhost:8080
```

---

## 🔹 Step 7 — Create new job

* Click **New Item**
* Name: `student-app-ci`
* Select: **Freestyle Project**

---

## 🔹 Step 8 — Configure build

Scroll → **Build section**

Add:

```text
Invoke top-level Maven targets
```

---

### Set:

**Goals:**

```text
clean install
```

---

### Advanced → POM path:

```text
C:\Users\SHEKAR H\student-app\student-app\pom.xml
```

⚠️ Important:

* No quotes
* Exact path

---

## 🔹 Step 9 — Run build

Click:

```text
Build Now
```

---

## ✔ Expected output

```text
[INFO] BUILD SUCCESS
Tests run: 1, Failures: 0
```

---

## 🔹 Step 10 — Verify JAR (CMD)

```bat
dir C:\Users\SHEKAR H\student-app\student-app\target
```

✔ Output:

```text
student-app-1.0-SNAPSHOT.jar
```

---

# 🟩 PART 3 — WSL (LINUX TERMINAL)

👉 Open WSL:

```bash
wsl
```

---

## 🔹 Step 11 — Check JAR from Windows

```bash
ls /mnt/c/Users/SHEKAR\ H/student-app/student-app/target/
```

✔ Output:

```bash
student-app-1.0-SNAPSHOT.jar
```

---

## 🔹 Step 12 — Go to Ansible folder

```bash
cd ~
mkdir -p ansible-lab
cd ansible-lab
```

---

## 🔹 Step 13 — Create inventory

```bash
nano ~/inventory.ini
```

Paste:

```ini
[local]
localhost ansible_connection=local
```

Save → CTRL+X → Y → Enter

---

## 🔹 Step 14 — Create playbook

```bash
nano deploy-artifact.yml
```

Paste:

```yaml
---
- name: Deploy Jenkins Artifact using Ansible
  hosts: local
  become: false

  vars:
    jar_source: "/mnt/c/Users/SHEKAR H/student-app/student-app/target/student-app-1.0-SNAPSHOT.jar"
    deploy_dir: "/tmp/deployments"
    app_name: "student-app"
    version: "1.0-SNAPSHOT"

  tasks:
    - name: Create deployment directory
      file:
        path: "{{ deploy_dir }}"
        state: directory

    - name: Verify JAR exists
      stat:
        path: "{{ jar_source }}"
      register: jar_stat

    - name: Fail if JAR not found
      fail:
        msg: "JAR not found!"
      when: not jar_stat.stat.exists

    - name: Copy JAR
      copy:
        src: "{{ jar_source }}"
        dest: "{{ deploy_dir }}/{{ app_name }}-{{ version }}.jar"

    - name: Create deployment info file
      copy:
        content: |
          APPLICATION={{ app_name }}
          VERSION={{ version }}
          DEPLOYED_BY=Ansible
        dest: "{{ deploy_dir }}/deployment-info.txt"

    - name: Success message
      debug:
        msg: "Deployment successful!"
```

Save → CTRL+X → Y → Enter

---

## 🔹 Step 15 — Run Ansible

```bash
ansible-playbook -i ~/inventory.ini deploy-artifact.yml
```

---

## ✔ Expected output

```text
PLAY RECAP
ok=8
failed=0
```

---

## 🔹 Step 16 — Verify deployment

```bash
ls -la /tmp/deployments/
```

✔ Output:

```text
student-app-1.0-SNAPSHOT.jar
deployment-info.txt
```

---

## 🔹 Step 17 — Check file

```bash
cat /tmp/deployments/deployment-info.txt
```

---

# 🧪 STEP 18 — FAIL TEST (IMPORTANT)

```bash
mv /mnt/c/Users/SHEKAR\ H/student-app/student-app/target/student-app-1.0-SNAPSHOT.jar /mnt/c/Users/SHEKAR\ H/student-app/student-app/target/test.jar
```

Run playbook → should fail

Restore:

```bash
mv /mnt/c/Users/SHEKAR\ H/student-app/student-app/target/test.jar /mnt/c/Users/SHEKAR\ H/student-app/student-app/target/student-app-1.0-SNAPSHOT.jar
```

---

# 🎯 FINAL RESULT

✔ Jenkins builds project
✔ Maven creates JAR
✔ Ansible deploys JAR
✔ Deployment verified

---

# 🧠 KEY POINTS

* Jenkins = CI
* Ansible = CD
* Artifact = JAR file
* `/mnt/c` = Windows access in Linux

---

# 💬 VIVA QUESTIONS

**CI/CD?**
Continuous Integration & Deployment

**Jenkins?**
Build automation tool

**Ansible?**
Deployment tool

**Artifact?**
Output file (JAR)

---

# 🏁 CONCLUSION

The CI/CD pipeline is successfully implemented using Jenkins for building and Ansible for deployment.

---

# 🔥 FINAL EXAM LINE

```text
Build in Jenkins → Deploy using Ansible → Verified in Linux
```

---

👉 This is **complete — nothing missing**
👉 You can **revise only this and write full program**

---

If you want:
👉 I can convert this into **perfect record writing format (with headings & diagrams)**


Good — this is the **last thing examiner checks** 👍
I’ll give you **exact final verification steps (short + important)**

---

# ✅ FINAL VERIFICATION (DO THIS AT END)

👉 All done in **WSL**

---

## 🔹 1. Check deployed files

```bash
ls -la /tmp/deployments/
```

✔ You MUST see:

```text
student-app-1.0-SNAPSHOT.jar
deployment-info.txt
```

---

## 🔹 2. Check deployment details

```bash
cat /tmp/deployments/deployment-info.txt
```

✔ You MUST see:

```text
APPLICATION=student-app
VERSION=1.0-SNAPSHOT
DEPLOYED_BY=Ansible
```

---

## 🔹 3. (Optional but strong proof 🔥)

Check file size matches:

```bash
ls -lh /tmp/deployments/
```

---

## 🔹 4. (Optional — show Jenkins output)

In browser:
👉 Open Jenkins → Console Output

✔ Show:

```text
BUILD SUCCESS
```

---

# 🎯 WHAT EXAMINER EXPECTS TO SEE

✔ Jenkins → BUILD SUCCESS
✔ JAR file created
✔ Ansible → deployed
✔ File exists in `/tmp/deployments`
✔ Info file created

---

# 🧠 FINAL CHECKLINE

```text
Jenkins build ✔
JAR created ✔
WSL access ✔
Ansible run ✔
Files verified ✔
```

---

# 💬 FINAL LINE TO SAY

> “The artifact was successfully built using Jenkins and deployed using Ansible, and the deployment was verified.”

---

# 🏁 DONE

👉 If all above outputs match →
👉 **Program 8 = FULL MARKS READY 💯**

---

If you want next:
👉 Program 9
👉 OR viva cheat sheet (1 page)
