# Student Subject Management ✅

**Simple C++ console app to manage student records and marks**

---

> ⚠️ Note: This project is a single-file, learning/demo application with several known issues and hard-coded credentials. See **Known Issues & Bugs** below.

---

## 🔧 Features

- Enter student records (name, roll no, course, class, contact)
- Store marks for 6 subjects (English, Programming C++, Pak Studies, Basic Electronics, ICT, Calculus)
- Show all records
- Search records by roll number
- Update a record
- Delete a single record or all records
- Calculate percentage and average (interactive)

---

## 🏷 Files

- `Student Subject Management.cpp` — main source file (single-file program)

---

## ▶️ Quick start (Windows)

1. Install a C++ compiler (e.g., MinGW or MSYS2 `g++`).
2. Open a terminal in the project folder and run:

```bash
# compile (quotes handle the space in filename)
g++ -o student "Student Subject Management.cpp"

# run (Windows)
student.exe
```

3. Login with the built-in admin credentials:

```
Username: Admin
Password: 1234
```

---

## 💡 Usage

- Use the menu numbers to select an operation (1–7).
- When entering multiple students, the code uses fixed-size arrays (max 20 entries).
- The percentage/average routine asks for marks and computes the average and percent.

---

## 📋 Data Model (as implemented)

- The program uses parallel fixed-size arrays:
  - `arr1..arr5` — strings for name, rollno, course, class, contact
  - `arr6..arr11` — ints for subject marks
  - `total` — current number of stored students

---

## ⚠️ Known Issues & Bugs

- arr size fixed to 20 with no bounds checks — may overflow if >20 entries are added.
- `deleterecord()` contains a typo: `arr8[j]=arr7[j+1];` should be `arr8[j]=arr8[j+1];` — this corrupts marks on delete.
- `else(a==2);` uses a semicolon and does not behave as intended (logic bug).
- Several `switch` cases lack `break` statements (case 5 and 6), causing fall-through behavior.
- `peravg()` overwrites subject arrays starting from index 0 — this may corrupt existing student data.
- Credentials are hard-coded (`Admin`/`1234`) — insecure for real usage.
- No input validation (non-numeric marks, string lengths, etc.) and little user feedback on invalid input.

---

## ✅ Suggested Improvements

- Refactor to use a `struct Student` and `std::vector<Student>` for safe dynamic storage.
- Add input validation and bounds checks.
- Fix the bugs listed in **Known Issues & Bugs** (delete typo, `else` logic, missing `break`s).
- Separate UI, data, and I/O logic; add unit tests.
- Replace hard-coded credentials with secure authentication (or remove login for a simple demo).
- Improve user prompts and handle spaces in input (use `std::getline`).
- Add save/load to a file (CSV/JSON) for persistence.

---

## 🧭 Contribution

This project appears to be an educational/demo assignment. If you want help with specific refactors (convert to `struct` + `vector`, fix bugs, add file persistence), open an issue or ask for the specific change and I can prepare a patch.

---

## 📜 License

No license specified — assume educational/demo use only. Add a `LICENSE` file if you want to clarify reuse terms.

---

> If you'd like, I can: 1) fix the deletion bug and missing breaks, 2) refactor to `struct` + `vector`, or 3) add file persistence. Tell me which one you want next. 🔧
