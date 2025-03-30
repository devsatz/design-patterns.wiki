# Adapter Pattern

## Overview
The **Adapter pattern** is a structural design pattern that allows objects with incompatible interfaces to work together by providing a **bridge** between them. It acts as a translator between different systems or interfaces without modifying their existing code.

### Key Concepts:
- **Target Interface:** The interface expected by the client.
- **Adaptee:** The existing class with an incompatible interface.
- **Adapter:** A wrapper that converts the interface of the Adaptee to the Target Interface.

## Real-Life Analogies
### 1. **Power Plug Adapter**
- Different countries have different power plug types.
- A power adapter allows a plug to fit into a different socket without changing the plug or socket itself.

### 2. **Legacy System Integration**
- Modern applications often need to integrate with legacy systems.
- An adapter can wrap legacy APIs and expose a modern interface for new clients.

---

## Java Implementation

### Step 1: Define the Target Interface
```java
interface MediaPlayer {
    void play(String audioType, String fileName);
}
```

### Step 2: Define the Incompatible Class (Adaptee)
```java
class AdvancedMediaPlayer {
    void playMp4(String fileName) {
        System.out.println("Playing MP4 file: " + fileName);
    }
    
    void playVlc(String fileName) {
        System.out.println("Playing VLC file: " + fileName);
    }
}
```

### Step 3: Create the Adapter Class
```java
class MediaAdapter implements MediaPlayer {
    private AdvancedMediaPlayer advancedMediaPlayer;
    
    public MediaAdapter(String audioType) {
        if (audioType.equalsIgnoreCase("mp4")) {
            advancedMediaPlayer = new AdvancedMediaPlayer();
        } else if (audioType.equalsIgnoreCase("vlc")) {
            advancedMediaPlayer = new AdvancedMediaPlayer();
        }
    }
    
    @Override
    public void play(String audioType, String fileName) {
        if (audioType.equalsIgnoreCase("mp4")) {
            advancedMediaPlayer.playMp4(fileName);
        } else if (audioType.equalsIgnoreCase("vlc")) {
            advancedMediaPlayer.playVlc(fileName);
        }
    }
}
```

### Step 4: Implement the Client Class
```java
class AudioPlayer implements MediaPlayer {
    private MediaAdapter mediaAdapter;
    
    @Override
    public void play(String audioType, String fileName) {
        if (audioType.equalsIgnoreCase("mp3")) {
            System.out.println("Playing MP3 file: " + fileName);
        } else if (audioType.equalsIgnoreCase("mp4") || audioType.equalsIgnoreCase("vlc")) {
            mediaAdapter = new MediaAdapter(audioType);
            mediaAdapter.play(audioType, fileName);
        } else {
            System.out.println("Invalid media type: " + audioType);
        }
    }
}
```

### Step 5: Using the Adapter Pattern
```java
public class AdapterPatternDemo {
    public static void main(String[] args) {
        AudioPlayer player = new AudioPlayer();
        
        player.play("mp3", "song.mp3");
        player.play("mp4", "video.mp4");
        player.play("vlc", "movie.vlc");
        player.play("avi", "clip.avi");
    }
}
```

### Output:
```
Playing MP3 file: song.mp3
Playing MP4 file: video.mp4
Playing VLC file: movie.vlc
Invalid media type: avi
```

---

## Benefits
✅ **Allows incompatible interfaces to work together** without modifying existing code.
✅ **Promotes reusability** by enabling integration with legacy code.
✅ **Follows the Open/Closed Principle**, allowing new adapters without modifying clients.

## When to Use
✅ When integrating **legacy systems with modern interfaces**.
✅ When an existing class has the required functionality but **an incompatible interface**.
✅ When you need a **wrapper** to bridge two different APIs.

## Drawbacks
❌ **Adds complexity** by introducing an extra layer of abstraction.
❌ **May lead to performance overhead** if used extensively.

## Variations
- **Class Adapter (Multiple Inheritance):** Uses inheritance instead of composition.
- **Object Adapter (Composition):** Uses delegation, which is more flexible.

## Conclusion
The **Adapter pattern** helps bridge the gap between incompatible interfaces, making it a key solution for **system integration, legacy