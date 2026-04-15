# LLM-Fine-Tuning
🚀 Llama-3-Uzbek: Data Science Fine-TuningUshbu loyiha Llama-3 (8B) modelini o'zbek tiliga va Data Science sohasiga moslashtirish (Fine-tuning) jarayonini o'z ichiga oladi. Loyiha NVIDIA RTX 3060 (12GB) videokartasida Unsloth frameworki yordamida amalga oshirildi.🛠 Texnologik StackModel: Llama-3-8B (4-bit Quantized)Framework: Unsloth (Fast Language Model Fine-tuning)Texnika: QLoRA (Quantized Low-Rank Adaptation)Platforma: Python / Jupyter Notebook📊 Dataset TuzilishiModelni o'qitishda Alpaca formatidagi o'zbekcha datasetdan foydalanildi. Dataset quyidagi ko'rinishga ega:JSON{
    "instruction": "Machine Learning nima?",
    "input": "",
    "output": "Machine Learning — bu ma'lumotlar asosida mustaqil qaror qabul qilishni o'rgatuvchi AI sohasi."
}
⚙️ Fine-Tuning ParametrlariParametrQiymatLoRA Rank (r)16LoRA Alpha16Learning Rate2e-4Max Steps60Batch Size2🧪 Natijalar (Inference)O'qitishdan so'ng model quyidagi savollarga aniq javob berdi:Savol: Turkiya poytaxti qayer?Javob: Turkiya poytaxti Ankara.Savol: Data Science nima?Javob: Ma'lumotlar fani — bu statistika, matematika va dasturlashni birlashtirgan sohadir.🚀 O'rnatishLoyihani ishga tushirish uchun quyidagi kutubxonalarni o'rnating:Bashpip install unsloth
pip install --no-deps xformers trl peft accelerate bitsandbytes
