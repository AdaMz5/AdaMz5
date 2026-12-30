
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
    { language: "Rust", level: "Learning" },
  ],
  skills: [
    { category: "Linux", 
      tool: ["Fedora", "Zsh", "Git", "QEMU/KVM"], 
    },
    {
      category: "AI / ML",
      focus: ["Machine learning", "Neural Networks", "Computer Vision"],
      libraries: ["NumPy", "PyTorch", "Matplotlib", "Scikit-Learn"],
    },
    {
      category: "Web Development",
      techStack: ["React", "Node.js", "TailwindCSS"],
    },
  ],
  currentFocus: [
        "Autonomous AI Systems",
        "Data Structures & Algorithms",
        "Software Engineering",
        "Deep Learning",
  ],
  researchInterests: [
        "Agentic AI",
        "Local Large Language Models",
        "Computer Use Agents",
        "Neural Network Architectures",
  ],
  spokenLanguage: [Language.Slovak, Language.English, Language.Czech],
  contacts: [{ platform: "Discord", name: "adamz_j" }],
};
```
