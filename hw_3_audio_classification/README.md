# Audio Classification

## Описание проекта

**Реализовано:** 

1. **Архитектура модели `AudioCNN`**:
   - CNN модель для классификации mel-spectrogram
   - Модель принимает на вход mel-spectrogram размером `[batch, n_mels, time_frames]` (128, 32)
   - Выход: логиты для 35 классов

2. **Методы `training_step` и `validation_step`** в классе `AudioClassificationModule`:
   - Шаг обучения с вычислением loss и метрик

- **Accuracy - 92,81** на валидационной выборке

**Структура проекта**

```text
hw_3_audio_classification/
├── hw_3_audio_classification.ipynb
└── README.md
```