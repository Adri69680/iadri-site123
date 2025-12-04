import os
from dotenv import load_dotenv
import openai

# Charger la clé API depuis le fichier .env
load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")

if not api_key:
    print("❌ Erreur : aucune clé API trouvée dans .env")
    exit()

openai.api_key = api_key

def ask_ai(message):
    response = openai.ChatCompletion.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": message}]
    )
    return response.choices[0].message["content"]

print("🤖 Bienvenue dans ton chatbot IA Q&A !")
print("Tape 'exit' pour quitter.\n")

# Première question de l'IA
question = ask_ai("Pose une question simple adaptée à un adolescent pour commencer une discussion.")

while True:
    print("🧠 IA :", question)
    user_answer = input("💬 Toi : ")

    if user_answer.lower() in ["exit", "quit", "stop"]:
        print("👋 Merci ! À bientôt.")
        break

    question = ask_ai(
        f"L'utilisateur a répondu : {user_answer}. "
        f"Pose une nouvelle question liée, adaptée et bienveillante."
    )

