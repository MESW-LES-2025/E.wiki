###  Domain Analysis — _Erasmus Porto Platform_

## **1. Domain Context**

The platform operates within the domain of international student integration in Porto, focusing on event discovery, participation, and community connection.  
It bridges two main groups:

- **Erasmus Students** — seeking updated, reliable, and engaging information about local events.
    
- **Event Organizers** — aiming to reach international students effectively and promote cultural and social engagement.
    

---

## **2. Main Domain Entities**

|Entity|Description|Key Attributes|
|:--|:--|:--|
|**User**|Any registered person on the platform (student or organizer).|`id`, `name`, `email`|
|**Student**|Erasmus student using the app to find and join events.|`university`, `country`|
|**Organizer**|Associations or institutions that create and manage events.|`organizationName`, `description`, `website`|
|**Event**|Cultural, social, or academic activity.|`id`, `title`, `description`, `date`, `time`, `location`, `category`|
|**Location**|Physical place or coordinates of an event.|`address`, `latitude`, `longitude`|
|**Personal Calendar**|Student’s personal list of saved events.|`id`, `userId`, `events[]`, `googleSync`|
|**Notification**|Message or alert about upcoming or favorite events.|`type`, `message`, `date`, `read`|

---

## **3. Main Relationships**

<img width="1126" height="599" alt="image" src="https://github.com/user-attachments/assets/4673b4e4-75f2-41c4-9bf1-a4ec8aec6eee" />

- An **Organizer** creates multiple **Events**.
    
- A **Student** can save or attend multiple **Events**.
    
- An **Event** belongs to one **Category** and one **Location**.
    
- A **Calendar** belongs to a **Student** and stores several **Events**.
---

## **4. Domain Use Cases**

| **Use Case**                   | **Description**                                               |
| ------------------------------ | ------------------------------------------------------------- |
| **Discover Events**            | Students browse and filter events by date, type, or location. |
| **Save / Register for Events** | Students add events to their personal calendar.               |
| **Google Calendar Sync**       | Students synchronize events with their Google Calendar.       |
| **Receive Notifications**      | Users receive alerts about upcoming or favorite events.       |
| **Create & Publish Events**    | Organizers submit and manage events.                          |
| **Profile Management**         | Both students and organizers can edit their profiles.         |


---

## **5. Business Rules**

1. Only verified organizers can publish public events.
    
2. Every event must have a defined date, location, and organizer.
    
3. Notifications are automatically triggered for saved or updated events.
    
4. The interface language adapts to the user's preferred language (EN/PT).