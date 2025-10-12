### Domain Analysis — _Erasmus Porto Platform_

## **1. Domain Context**

The platform operates within the domain of international student integration in Porto, focusing on event discovery, participation, and community connection.  
It bridges two main groups:

- **Erasmus Students** — seeking updated, reliable, and engaging information about local events.
- **Event Organizers** — aiming to reach international students effectively and promote cultural and social engagement.

---

## **2. Main Domain Entities**

| Entity                | Description                                                   | Key Attributes                                                                  |
| :-------------------- | :------------------------------------------------------------ | :------------------------------------------------------------------------------ |
| **User**              | Any registered person on the platform (student or organizer). | `id`, `name`, `email`, `password`, `profilePicture`                             |
| **Student**           | Erasmus student using the app to find and join events.        | `erasmusUniversity`, `birthCountry`, `bio`, `following`, `calendar`             |
| **Organizer**         | Associations or institutions that create and manage events.   | `description`, `followers`                                                      |
| **Event**             | Cultural, social, or academic activity.                       | `id`, `title`, `description`, `dateTime`, `location`, `categories`, `attendees` |
| **Location**          | Physical place or coordinates of an event.                    | `address`, `latitude`, `longitude`                                              |
| **Personal Calendar** | Student’s personal list of saved events.                      | `id`, `userId`, `events[]`, `googleSync`                                        |
| **Notification**      | Message or alert about upcoming or saved events.              | `id`, `recipients`, `type`, `message`, `date`, `readBy`                         |

---

## **3. Main Relationships**

<img width="1038" height="651" alt="drawio uml class diagram" src="https://github.com/user-attachments/assets/d5d83a0e-5c4c-4221-9716-6784ab21178d" />

[Diagram Link (Editable)](https://drive.google.com/file/d/1p9oTdsFEC8CorWU4eH1mjg18cLkAI-s6/view?usp=sharing)


- A **User** can be either a **Student** or an **Organizer**.

- An **Organizer** can create multiple **Events**.

- A **Student** can save and attend multiple **Events** and follow multiple **Users**.

- An **Event** belongs to one **Location** and at least one **Category**.

- A **Calendar** belongs to one **Student** and stores several **Events**.

---

## **4. Domain Use Cases**

| **Use Case**                   | **Description**                                                                               |
| ------------------------------ | --------------------------------------------------------------------------------------------- |
| **Discover Events**            | Students browse and filter events by date, type, or location, alongside an interactive map.   |
| **Save / Register for Events** | Students save or register for events in their personal calendar.                              |
| **Google Calendar Sync**       | Students synchronize events with their Google Calendar.                                       |
| **Receive Notifications**      | Users receive notifications about registered, upcoming or saved events.                       |
| **Create & Publish Events**    | Organizers publish and manage events and their details.                                       |
| **Profile Management**         | Both students and organizers can edit their user profiles.                                    |
| **User Followers**             | Students can follow other students or organizers to receive feed updates on their activities. |

---

## **5. Business Rules**

1. Only verified organizers can publish public events.
2. Every event must have a defined date, location, and organizer.
3. Notifications are automatically triggered for events that a user has saved or registered for.
4. The interface language adapts to the user's preferred language (EN/PT).
