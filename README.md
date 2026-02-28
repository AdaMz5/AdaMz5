
```typescript
import { Profile, Language } from "@adamz/profile";

export const AdaMz5: Profile = {
  realName: "Adam",
  userName: "AdaMz5",
  targetRole: "AI/ML Engineer",
  myFavoriteOS: "Linux",
  favoriteIDE: "Neovim",
  programmingLanguages: [
    { language: "Python", level: "Intermediate" },
    { language: "TypeScript", level: "Learning" },
    { language: "JavaScript", level: "Learning" },
    { language: "Rust", level: "Want to Learn" },
  ],
  skills: [
    { category: "Linux", tool: ["Bash"] },
    {
      category: "AI / ML",
      focus: ["Machine learning", "Neural Networks"],
      libraries: ["NumPy", "PyTorch", "Matplotlib", "Scikit-Learn"],
    },
    {
      category: "Web Development",
      techStack: ["React", "Node.js", "TailwindCSS"],
    },
  ],
  spokenLanguage: [Language.Slovak, Language.English, Language.Czech],
  contacts: [{ platform: "Discord", name: "adam_56" }],
};
```
