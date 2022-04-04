# Hotel Presidency Chatbot 🏨🤖

**Created by Anand Wankhade**

## Overview
A context-aware **Conversational AI** designed for the hospitality industry, specifically tailored for *Hotel Presidency*. This chatbot handles room reservations, provides local tour guides (e.g., Marine Drive, Fort Kochi), and answers 20+ Frequently Asked Questions (FAQs) about hotel amenities, policies, and services.

Built using the **Rasa Framework**, it features a robust NLU model and custom Python actions to manage complex dialogue flows and dynamic data.

## Key Features
-   **Dynamic Room Booking**: Collects user details (check-in/out dates, room type, guest count) through a conversational form (`BookRoomForm`).
-   **Rich Media Responses**: Utilizes carousels, buttons, and images to display room types (Deluxe, Suite) and local attractions.
-   **Local Guide**: Provides information and location maps for nearby tourist spots like Marine Drive and Mattancherry.
-   **FAQ Handling**: Smartly responds to queries about breakfast timings, cancellation policies, parking, and more.
-   **Context Management**: Maintains conversation context to handle interruptions and multi-turn dialogues effectively.

## Tech Stack
-   **Framework**: Rasa Open Source (NLU + Core)
-   **Language**: Python 3.8+
-   **Integration**: Facebook Messenger (Channel), REST API

## Project Structure
-   `actions/`: Custom Python code for executing logic (booking validation, external API calls).
-   `data/`: Training data for NLU (intents) and Core (stories/rules).
-   `domain.yml`: Defines the chatbot's universe (intents, entities, slots, responses).
-   `config.yml`: Pipeline configuration for the NLU model (DIETClassifier, ResponseSelector).
-   `credentials.yml`: Configuration for external channels (Facebook, REST). **Note: Secrets are scrubbed.**

## Setup & Run
1.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
2.  **Train the Model**:
    ```bash
    rasa train
    ```
3.  **Run Actions Server** (in a separate terminal):
    ```bash
    rasa run actions
    ```
4.  **Talk to the Bot**:
    ```bash
    rasa shell
    ```

## Future Improvements
-   Integration with a real-time Hotel Property Management System (PMS) for live inventory.
-   Voice interface support using Rasa Voice.

---
*This project is a showcase of building production-grade conversational AI systems.*
