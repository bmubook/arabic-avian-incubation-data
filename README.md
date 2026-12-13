# Arabic Avian Egg Incubation Dataset (9 Bird Species) — بيانات وجداول تفقيس الطيور بالعربية

Open, structured Arabic dataset covering incubation duration, lockdown days, candling schedules, temperature, humidity, and troubleshooting tips for **9 bird and poultry species**, maintained by **[Raho (رهو)](https://raho.app)**.

قاعدة بيانات مفتوحة ومنظّمة لمواعيد ودرجات الحرارة والرطوبة والتشميع وإيقاف التقليب لـ **9 أنواع من الطيور والدواجن** بالعربية، مقدّمة ومحدّثة من منصة **[رهو للطيور](https://raho.app)**.

> **Live Interactive Calculator / الحاسبة التفاعلية المباشرة:**  
> [https://raho.app/knowledge/hatching](https://raho.app/knowledge/hatching)

---

## Included Species Schedule / جدول الأنواع الـ 9

| النوع (Species) | المدة (Days) | إيقاف التقليب (Lockdown) | أيام التشميع (Candling) | حرارة التحضين (Incubation Temp) | رطوبة التحضين | رطوبة الفقس (Hatch) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| دجاج بلدي ولاحم (Chicken) | 21 | اليوم 18 | 7, 14 | 37.7°م (99.8°ف) | 50% – 55% | 65% – 70% |
| حمام لاحم فرنسي وبلدي (Pigeon) | 18 | اليوم 15 | 5, 12 | 37.6°م (99.7°ف) | 55% | 65% – 70% |
| سمان تكساس وياباني (Quail) | 17 | اليوم 14 | 6 | 37.7°م (99.8°ف) | 50% – 55% | 65% – 70% |
| بط بكيني وفرنسي (Pekin Duck) | 28 | اليوم 25 | 7, 14 | 37.5°م (99.5°ف) | 55% – 60% | 75% – 80% |
| بط مسكوفي / سوداني (Muscovy Duck) | 35 | اليوم 32 | 10, 20 | 37.5°م (99.5°ف) | 55% – 60% | 75% – 80% |
| ديك رومي (Turkey) | 28 | اليوم 25 | 9, 18 | 37.5°م (99.5°ف) | 55% | 70% – 75% |
| وز (Goose) | 30 | اليوم 27 | 10, 20 | 37.5°م (99.5°ف) | 60% – 65% | 75% – 80% |
| بادجي — حضّانة يدوية (Budgie) | 18 | اليوم 15 | 5, 12 | 37.2°م (99.0°ف) | 50% – 55% | 65% |
| كوكتيل / كروان — حضّانة (Cockatiel) | 19 | اليوم 16 | 6, 13 | 37.2°م (99.0°ف) | 50% – 55% | 65% |

---

## Dataset Structure & Usage (`data/incubation-species.json`)

The JSON dataset contains:
- `incubatorTypes`: Guidance for automatic (`auto`), semi-automatic (`semi`), and manual (`manual`) egg turners.
- `species`: Full structured parameters for all 9 species.
- `troubleshooting`: 5 common incubation problems, root causes, and practical fixes.

### Quick JavaScript Example

```js
import dataset from './data/incubation-species.json' with { type: 'json' };

function getSchedule(speciesId, startDateIso) {
  const sp = dataset.species.find((item) => item.id === speciesId);
  if (!sp) throw new Error(`Unknown species: ${speciesId}`);

  const start = new Date(`${startDateIso}T00:00:00Z`);
  const addDays = (d) => new Date(start.getTime() + d * 86400000).toISOString().slice(0, 10);

  return {
    species: sp.name,
    lockdownDate: addDays(sp.lockdownDay),
    hatchDate: addDays(sp.days),
    candlingDates: sp.candlingDays.map(addDays),
    tempIncubation: sp.tempIncubation,
    humidityHatch: sp.humidityHatch,
  };
}

console.log(getSchedule('quail', '2026-12-13'));
```

---

## Related Free Arabic Avian Resources (منصة رهو)

- **Main Platform (السوق السعودي المتخصص للطيور):** [https://raho.app](https://raho.app)
- **Interactive Egg Incubation Calculator (حاسبة وجدول التفقيس):** [https://raho.app/knowledge/hatching](https://raho.app/knowledge/hatching)
- **Arabic Bird Genetics & Mutation Calculator (حاسبة جينات وطفرات الطيور):** [https://raho.app/knowledge/genetics](https://raho.app/knowledge/genetics)
- **Illustrated Avian Vet Triage Guide (دليل إسهال الطيور وخمول الببغاوات):** [https://raho.app/articles/bird-diarrhea-parrot-lethargy-vet-guide](https://raho.app/articles/bird-diarrhea-parrot-lethargy-vet-guide)
- **Verified Saudi Avian Vet Clinics & Bird Shops Directory (دليل العيادات والمحلات):** [https://raho.app/markets/clinics](https://raho.app/markets/clinics)
- **Live Saudi Bird Price Index (مؤشر أسعار الطيور في السعودية):** [https://raho.app/prices](https://raho.app/prices)

---

## License

Released under the [MIT License](LICENSE). Attribution to [Raho (https://raho.app)](https://raho.app) is appreciated.
