
cd D:\full-adder-educational-kit

$readme = @'
<h1 align="center">➕ Full Adder</h1>

<p align="center">
  Educational Digital Electronics Hardware Kit
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-Digital%20Electronics-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/PCB-Altium%20Designer-A5915F?style=flat-square&logo=altiumdesigner"/>
  <img src="https://img.shields.io/badge/Logic-Full%20Adder-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Application-EdTech-purple?style=flat-square"/>
</p>

## 📖 Overview

Full Adder is an educational hardware kit designed to introduce
students to binary arithmetic and combinational logic circuits
through hands-on experiments.

The project demonstrates the fundamental operation of a
one-bit full adder circuit using a custom PCB.

## ✨ Key Features

- One-bit binary addition.
- Three binary inputs: A, B, and Carry-in.
- Two binary outputs: Sum and Carry-out.
- Practical exploration of combinational logic.
- Custom PCB design.
- Hands-on digital electronics education.
- Illustrated user manual.

## 📸 Hardware Design

<p align="center">
  <img src="images/full-adder-pcb.png" width="70%" alt="Full Adder PCB"/>
</p>

<p align="center">
  <em>Full Adder custom PCB</em>
</p>

## 🛠️ Tools & Technologies

| Category | Technology |
|---|---|
| PCB Design | Altium Designer |
| Circuit Design | Digital Logic |
| Logic Circuit | Full Adder |
| Arithmetic | Binary Addition |
| Application | Electronics Education |

## 📂 Project Files

| Directory | Description |
|---|---|
| [hardware/altium](hardware/altium/) | Altium design files |
| [images](images/) | Product images |
| [docs](docs/) | Product documentation |

📄 [Full Adder User Manual (Vietnamese)](docs/Full_Adder_User_Manual_VI.pdf)

---

<p align="center">
  <strong>Nguyen Minh Thanh</strong><br>
  Electronics & Telecommunications Engineering
</p>
'@

[System.IO.File]::WriteAllText(
    (Join-Path (Get-Location).Path "README.md"),
    $readme,
    (New-Object System.Text.UTF8Encoding($false))
)
