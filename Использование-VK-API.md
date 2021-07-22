## Базовое использование VK-API.
  ### Ивенты
  - **[Список ивентов](https://github.com/U61vashka/VK-API-Spigot-Bungee/wiki/%D0%98%D0%B2%D0%B5%D0%BD%D1%82%D1%8B-VK-API)**

  **Спигот**
```

import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

import com.ubivashka.vk.spigot.events.VKMessageEvent;

public class VKListener implements Listener{
	
	@EventHandler
	public void onVKMessage(VKMessageEvent e) {
          
	}
}
```
  **Банжа**
```

import net.md_5.bungee.api.plugin.Listener;

import com.ubivashka.vk.bungee.events.VKMessageEvent;

public class VKListener implements Listener{
	
	@EventHandler
	public void onVKMessage(VKMessageEvent e) {
		
	}
}
```
- ## Внимание, не путайте ивенты банжи и баккита, иначе получите ошибку при регистрации класса VKListener
