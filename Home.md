# 🆘 HeThongCuuHo_OpenSource – Wiki Home

Welcome to the official Wiki for **HeThongCuuHo_OpenSource** – an open-source disaster rescue management system built with **.NET 8 MVC**, designed to support emergency operations during floods, storms, and natural disasters.

This Wiki provides:
- Overview of the system  
- Installation guide  
- Architecture documentation  
- Roadmap  
- Contribution guide  
- Technical references  

---

# 🌟 Project Overview

**HeThongCuuHo_OpenSource** helps:
- Receive rescue requests from civilians  
- Track real-time locations (GPS)  
- Coordinate rescue teams  
- Provide dashboards for rescuer & admin  
- Aggregate safe reports  
- Display all incidents on maps  
- Prioritize emergencies using a risk engine  

The system is open-source and designed to support communities, volunteer rescue teams, and local authorities.

---

# 🚨 Key Features

### 👤 Civilian (Anonymous User)
- Submit emergency rescue request  
- Auto GPS detection  
- Upload incident photos  
- Mark themselves as safe  
- No login required  

### 🚑 Rescuer
- Register rescuer profile  
- Define operating area & radius  
- Dashboard with prioritized nearby requests  
- Distance calculation (GeoService)  
- Accept → In progress → Completed workflow  
- Leaflet rescue map  
- Notification logs  

### 🛠 Admin Panel
- System overview dashboard  
- New requests in last 1h / 24h  
- Unified map (Requests + Safe Reports + Shelters)  
- Manage rescuers  
- Export CSV  

---

# 🧱 System Architecture

The system follows clean MVC:

Controllers/  
Models/  
Views/  
Services/  
Data/  
wwwroot/  

Core components:
- ASP.NET MVC  
- EF Core Code First  
- Identity Authentication  
- Leaflet Map  
- RiskCalculatorService  
- GeoService  

---

# 🛠 Installation

## Requirements
- .NET 8 SDK  
- SQL Server  
- Visual Studio or VS Code  

## Steps
1. Update `appsettings.json`  
2. Run migrations:  
dotnet ef migrations add Init  
dotnet ef database update  
3. Run web:  
dotnet run  

Default accounts:  
Admin: admin@rescuehub.local / Admin@123  
Rescuer: rescue1@rescuehub.local / Rescue@123  

---

# 🗺 Roadmap

## Planned v2:
- SignalR realtime map  
- Firebase / OneSignal notifications  
- Flutter mobile app  
- PWA offline support  
- Zalo OA / SMS integration  
- GIS heatmaps  
- Advanced mission routing  

---

# 🤝 Contribution Guide

1. Fork repo  
2. Create feature branch  
3. Commit changes  
4. Open PR  

---

# 📄 License

MIT License  
Free for personal and commercial use.

---

# ❤️ Credits

Developed by **Nguyễn Khắc Danh**. Contributions welcome.

