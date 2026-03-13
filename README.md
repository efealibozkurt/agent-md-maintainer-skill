# agent-md-maintainer-skill

Kod yazma çalışmalarından sonra `agent.md` dosyasını
otomatik olarak güncel ve özlü tutan bir AI agent skill'i.

## Ne Yapar?
Her kod değişikliğinin ardından `agent.md` dosyasını şu bilgilerle günceller:
- Projeye genel bakış
- Dosya haritası (roller ve bağlantılar)
- Önemli akışlar
- Son değişiklikler

## Neden Kullanmalısın?
Büyük projelerde agent'ın her seferinde tüm kodu okuması
yerine, `agent.md` sayesinde projeyi saniyeler içinde kavraması sağlanır.
Zaman ve token tasarrufu yapar.

## Klasör Yapısı
```
agent-md-maintainer/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── agent-md-example.md
```

## Kullanım
Skill zip dosyasını AI platformuna yükleyerek aktif edebilirsin.
