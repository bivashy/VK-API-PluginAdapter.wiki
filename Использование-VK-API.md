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
## Использование методов с VK Java SDK
### Внимание!!! Все методы VK Java SDK могут использоваться и в спиготе и в бакките
 - ### Условия методов
      - **Если вы собираетесь отправить сообщение/конвертировать буквенный id юзера в цифренный, нужно использовать метод execute() (Не касается создания объектов к примеру клавиатур)**
    - **При использовании execute, этот метод выкинет API exception(Ошибка на стороне сервера(Примеры: синтаксическая ошибка, неправильный аргумент)), либо же ClientException(Ошибка на стороне клиента (Пример: нету доступа к сайту)). Поэтому всегда нужно закрывать с помощью try catch эти ошибки.**
    - **В некоторых методах ВК API присутствует GroupActor, и вместо него используется UserActor. Не пытайтесь использовать ивент если там нужно передать UserActor или ServiceActor (Если конечно же нету ключа доступа к вк аккаунту)**
        - **К примеру:**
```private final static VkApiClient vk = VKAPI.getInstance().getVK();
	private final static GroupActor actor = VKAPI.getInstance().getActor();

	private void createPoll() {
                //У нас возникает синтаксическая ошибка, потому что create принимает UserActor, но не принимает GroupActor. Из чего мы можем понять то что нельзя создать опрос через группу используя VK-API
		vk.polls().create(actor);
	}
```
 - ### Использования метода с страницы ВК. [Клик](https://vk.com/dev/messages.send)
    - Метод messages.send отправляет сообщение по userId или же peerId (К примеру его можно получить с класса Conservation или же Message)
```
private final static VkApiClient vk = VKAPI.getInstance().getVK();
	private final static GroupActor actor = VKAPI.getInstance().getActor();
	private final static Random random = new Random();
	@EventHandler
	public void onMessage(VKMessageEvent e) {
		try {
			vk.messages().send(actor).randomId(random.nextInt(10000)).peerId(e.getPeer()).message("Текст сообщения").execute();
		} catch (ApiException | ClientException e1) {
			e1.printStackTrace();
		}
	}
```
import java.util.Random;

import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

import com.ubivashka.vk.spigot.VKAPI;
import com.ubivashka.vk.spigot.events.VKMessageEvent;
import com.vk.api.sdk.client.VkApiClient;
import com.vk.api.sdk.client.actors.GroupActor;
import com.vk.api.sdk.exceptions.ApiException;
import com.vk.api.sdk.exceptions.ClientException;

public class VKListener implements Listener{
	private final static VkApiClient vk = VKAPI.getInstance().getVK();
	private final static GroupActor actor = VKAPI.getInstance().getActor();
	private final static Random random = new Random();
	@EventHandler
	public void onMessage(VKMessageEvent e) {
		try {
                              // Сначало мы добавляем в метод send аргумент GroupActor (Чтобы передался его
			// id), после этого добавляем randomId(его обязательно нужно передавать, иначе
			// VK выведет ошибку), выставляем peerId (вместо него мы можем использовать
			// userId, чтобы написать только 1 человеку), поле message обязательно если в
			// сообщений нету прикрепленных фотографий, или фото
			vk.messages().send(actor).randomId(random.nextInt(10000)).peerId(e.getPeer()).message("Текст сообщения").execute();
		} catch (ApiException | ClientException e1) {
			e1.printStackTrace();
		}
	}
}
```