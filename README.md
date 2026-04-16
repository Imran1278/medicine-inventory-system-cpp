# Medicine Inventory System
A robust C++ application designed to streamline the management of medicine stocks and records for pharmacies or small clinics.

## 📋 Features
- **Medicine Record Management:** Add and maintain details of various medicines like Panadol, Cetamol, etc[cite: 11222].
- **Stock Tracking:** Monitor stock levels with automated record-keeping for inventory updates[cite: 11223].
- **Categorization:** Organize medicines by type using a dedicated classification system[cite: 11224].
- **Persistent Storage:** Uses text-based databases (`.txt` files) to ensure data is saved even after the application closes[cite: 11222, 11223].

## 🛠️ Technical Stack
- **Language:** C++ [cite: 11225]
- **Storage:** File Handling (Flat-file database) [cite: 11222]
- **Environment:** Console Application [cite: 11232]

## 📂 Project Structure
- `main.cpp`: The primary source code containing the application logic[cite: 11225].
- `database/`: Contains the data storage files:
  - `medicine_record.txt`: Stores medicine names and basic info[cite: 11222].
  - `stock_record.txt`: Keeps track of available quantities[cite: 11223].
  - `type_list.txt`: Defines categories for the inventory[cite: 11224].

## 🚀 How to Run
1. Ensure you have a C++ compiler (like GCC or MinGW) installed.
2. Clone the repository.
3. Compile the source code:
   ```bash
   g++ main.cpp -o MedicineInventory
