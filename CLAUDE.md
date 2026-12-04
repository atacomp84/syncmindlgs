# SyncMind — çalışma notları (Claude Code için)

- **Ne:** LGS'ye hazırlanan öğrenciler için öğretmen–öğrenci takip uygulaması: ödev verme ve takibi (geciken ödev uyarıları), deneme sınavı kayıtları, rozetler, Word raporu. Roller: `teacher`, `student`.
- **Bu kopya:** Aynı uygulamanın üç deposu var: `SyncMind-copy`, `SyncMindyeni`, `syncmindlgs`. Bu depo herkese açık. `src/` klasörü `SyncMindyeni` ile aynı; `SyncMind-copy`'deki daha yeni `DashboardPage.tsx` düzeltmesi (sonsuz döngü) burada yok. Derleme çıktısı `dist/`, `.gitignore`'da olmasına rağmen depoya girmiş. Hangisinin asıl depo olduğu yazılı değil; büyük bir değişiklikten önce kullanıcıya sor.
- **Teknik:** Dyad şablonu: React, TypeScript, Vite, Tailwind, shadcn/ui, React Router, TanStack Query, Supabase, Capacitor (Android / iOS).
- **Kurallar:** `AI_RULES.md`'ye uy: rotalar `src/App.tsx`'te kalır, sayfalar `src/pages/`, bileşenler `src/components/`; `src/components/ui/` altındaki shadcn dosyalarını düzenleme, gerekirse yeni bileşen yaz.
- **Yapı:**
  - `src/pages/` — `Index`, `RegisterPage`, `DashboardPage` (3.000+ satır; uygulamanın büyük kısmı burada), `NotFound`
  - `src/components/` — ödev formu ve uyarısı, deneme sınavı formu, kayıt formları, rozet ve kutlama animasyonları, PWA kurulum istemi
  - `src/contexts/SessionContext.tsx` — oturum; `src/data/lgsCurriculum.ts` — LGS müfredatı; `src/lib/reportGenerator.ts` — Word raporu (`docx`, `file-saver`)
  - `supabase/functions/` — `check-overdue-assignments`, `delete-student`, `student-signup`
- **Supabase:** Tablolar `profiles`, `students`, `assignments`, `badges`, `trial_exams`. İstemci `src/integrations/supabase/client.ts`. `.env` depoda (proje adresi ve anon anahtar). **Üç kopya da aynı Supabase projesine bağlı**; birinde yapılan veri ya da şema değişikliği hepsini etkiler.
- **Komutlar:** pnpm kullanılıyor (`pnpm-lock.yaml`): `pnpm dev`, `pnpm build`, `pnpm lint`. Test yok.
- **Mobil:** `android/` ve `ios/` Capacitor projeleri; `capacitor.config.ts`'te `appId` hâlâ `com.example.syncmind`, mağazaya çıkmadan önce değişmeli.
- **Yayın:** `vercel.json` var (statik derleme, tek sayfa yönlendirmesi). Vercel'e bağlıysa `main`'e push yayın demektir.
- **Dil:** Kullanıcıyla Türkçe konuş; arayüz Türkçe.
