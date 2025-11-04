## Multi-Agent Workflow Overview

Our agent system is built using the **[AutoGen Framework](https://microsoft.github.io/autogen/)**,  
which allows multiple AI agents to collaborate in a structured workflow.

This function ensures the entire workflow of **multi-agent coordination** —  
where different agents (User, Recommender, Reasoner, etc.) interact step-by-step to simulate an intelligent dialogue.

---

### Workflow Structure

<img width="832" height="480" alt="Workflow Diagram" src="https://github.com/user-attachments/assets/7bdbfcd4-7e0c-479a-93fd-f4028a21cae4" />

Each agent has a specific responsibility:
| Agent | Role | Description |
|--------|------|-------------|
| `UserProxyAgent` | Simulated User | Sends shopping-related queries (e.g., *"Recommend a laptop under $1000"*) |
| `RecommenderAgent` | Product Recommender | Generates recommendations based on retrieved or reasoning data |
| `ReasonerAgent` | Explanation Agent | Explains the rationale behind recommendations |

---

### Question File Format

For now, the input question file must follow this structure:

<img width="833" height="823" alt="Question Format" src="https://github.com/user-attachments/assets/f6b69a66-d44d-4c99-9899-bdfa3ee555ea" />

Each **key** is a user ID,  
and the **value** is a list of natural-language questions for that user.


### Agent Output Example JSON:
```json
{
  "Hao": [
    {
      "content": "Can you help me find a good moisturizer for dry skin?",
      "role": "user",
      "name": "User_Hao"
    },
    {
      "content": "Absolutely! I’d be happy to help you find a great moisturizer for dry skin. To give you the best recommendation, I’ll need a few details:\n\n1. **Skin Concerns**: Are you dealing with flakiness, redness, irritation, or just general dryness?\n2. **Skin Type**: Do you have sensitive skin, or are you okay with fragrance or other ingredients?\n3. **Budget**: Are you looking for something affordable, mid-range, or premium?\n4. **Texture Preference**: Do you prefer a lightweight gel, rich cream, or something with a lotion-like consistency?\n5. **Any Allergies or Ingredients to Avoid**? (e.g., alcohol, fragrances, parabens, etc.)\n\n—\n\nBut in the meantime, here are some top-rated moisturizers for dry skin (based on dermatologist recommendations and customer reviews):\n\n### 🌿 **For Sensitive & Very Dry Skin:**\n- **CeraVe Moisturizing Cream** – Contains ceramides and hyaluronic acid; fragrance-free, non-comedogenic.\n- **La Roche-Posay Toleriane Double Repair Face Moisturizer** – Great for sensitive skin with ceramides and niacinamide.\n- **Aveeno Calm + Restore Oat Gel Moisturizer** – Soothing oat-based formula, perfect for irritated or red dry skin.\n\n### 💧 **For Lightweight, Fast-Absorbing Dry Skin:**\n- **Neutrogena Hydro Boost Water Gel** – Hyaluronic acid-based, lightweight, great for daytime.\n- **Vanicream Moisturizing Cream** – Hypoallergenic, fragrance-free, and works well for eczema-prone skin.\n\n### 🧴 **For Extra-Intense Hydration (Nighttime or Very Dry Skin):**\n- **First Aid Beauty Ultra Repair Cream** – Rich, healing, with shea butter and ceramides.\n- **Kiehl’s Ultra Facial Cream** – Luxurious, deeply hydrating, and loved for its “skin-nourishing” feel.\n\n—\n\n💡 **Pro Tip**: Look for ingredients like:\n- **Ceramides** (repair skin barrier)\n- **Hyaluronic Acid** (locks in moisture)\n- **Glycerin** (humectant)\n- **Shea Butter or Squalane** (emollients)\n- **Oat Extract or Allantoin** (soothing)\n\n—\n\nLet me know your preferences, and I’ll narrow it down to the perfect match for you! 😊🧴",
      "role": "user",
      "name": "Recommender_Hao_agent"
    },
  ],
  "Dai": [
    {
      "content": "Can you help me find a stylish summer dress under $50?",
      "role": "user",
      "name": "User_Dai"
    },
  ],
}