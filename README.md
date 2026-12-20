# Automated Warehouse

I programmed this automated pallet storage system in **Siemens TIA Portal V16** and simulated it in **Factory I/O**. The infeed conveyor brings pallets to a stacker crane, which carries them to storage slots in the rack.

**PLC:** Siemens SIMATIC S7-300, **CPU 313C-2 DP** (`6ES7313-6CG04-0AB0`).

## Factory I/O demos

- [Demo 1: Loading the rack](https://github.com/Abobaker11/Automated-Warehouse/releases/download/factory-io-demo/Automated-Warehouse-1.mp4) shows pallets arriving on the infeed conveyor and the crane moving them into a mostly empty rack.
- [Demo 2: Repeated storage cycles](https://github.com/Abobaker11/Automated-Warehouse/releases/download/factory-io-demo/Automated-Warehouse-2.mp4) shows the crane moving between the infeed and different rack positions as more slots are filled.

## How to open the project

1. Download [Automated_Warehouse_TIA_V16.zip](https://github.com/Abobaker11/Automated-Warehouse/raw/main/Automated_Warehouse_TIA_V16.zip).
2. Extract the entire ZIP.
3. Open `Automated warehouse.ap16` in Siemens TIA Portal V16. Keep the other project files and folders alongside it.
