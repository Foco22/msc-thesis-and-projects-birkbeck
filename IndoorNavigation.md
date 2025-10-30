# Indoor Birkbeck: Building an Indoor Navigation System

## Inspiration

When you start studying at Birkbeck — especially as an international student — it’s often very difficult to find the classrooms where your lessons take place.  
In fact, you can easily feel lost and need to ask the reception staff for help. You’ve just arrived in a new country, and you may feel shy or embarrassed to ask due to the language barrier or other complications.

Additionally, receptionists usually have to answer the same questions repeatedly, as many students face the same issue. They end up responding to the same query multiple times every day.

Along with that, I was selected for the Pioneer Birkbeck Programme (Cohort 2025/26) with this idea, so they will support me in developing and growing it as part of the program.

---

## Reality

In reality, the university has posters and directional signs on the walls and hallways to help students reach their classrooms.  
However, sometimes these signs are confusing or unclear. As a result, people still prefer to ask receptionists directly where a specific room (e.g., “Room XXX”) is located, as they tend to trust human guidance more than printed signs.

---

## Problem

The problem can be divided into two main parts:

### Students
Many international and local students struggle to find their classrooms because the university buildings are large and complex.  
The signage is sometimes insufficient or unclear, causing students to get lost or arrive late to class.

### Receptionists
Receptionists are repeatedly asked the same questions by different students or visitors.  
For example, if a class has 20 students, it’s likely that 3 or 4 of them will ask the same thing about where the room is.

---

## Solution

Development of an MVP using a **web app** that helps students navigate to their classrooms by showing them a map from a starting point to their destination.

This project can be divided into **two stages**:

1. **Web App:**  
   Displays the building map and guides students from a starting point (Library, Café, Main Entrance) to a destination (classroom), **without real-time geolocation**.

2. **Android Application:**  
   Uses **Wi-Fi fingerprinting** technology to provide **real-time indoor positioning**, guiding users from point A to point B within the building.

---

## Key Behaviors

### Minimal Tech Plan / Stack

#### Initial Version
- Web App hosted on **Vercel**  
- Building layout map with classrooms and key areas  
- Backend containing the map data (**JSON**)  
- Database for **user authentication**  
- **GitHub** repository and **Actions** for CI/CD  
- **Postman** for API testing  
- Basic **3D model** of the building  

#### Final Version
- Native Android app built with **Kotlin + Jetpack Compose**  
- **Wi-Fi Scanning** capabilities  
- **Wi-Fi Fingerprinting** to collect signal samples (RSSI, BSSID)  
- **Backend API** providing real-time location predictions based on a **k-NN model**, trained with Wi-Fi signal samples collected throughout the building  
- Database for **user authentication**  
- **GitHub** repository and **Actions** for CI/CD  
- **Postman** for API testing  
- Full **3D building model**

---

## Goal

**Deliver a minimal MVP that:**
- Provides a **web app** accessible through **QR codes** placed at key points across the campus.
- Allows students to easily navigate and find their classrooms using a guided map.

**If the MVP proves successful:**
- Develop a **full mobile application** with the advanced features mentioned above, including real-time indoor positioning and enhanced 3D navigation.

---

## Summary

| Stage | Platform | Goal | Key Tech |
|--------|------------|------|-----------|
| MVP | Web (Vercel) | Show path from A to B | React, Tailwind, JSON backend |
| Full App | Android (Kotlin) | Real-time indoor navigation | Wi-Fi fingerprinting, k-NN model, FastAPI backend |

---