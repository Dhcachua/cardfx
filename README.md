# CardFX — Kho hiệu ứng thẻ bài bằng code

**12 hiệu ứng thẻ bài vẽ hoàn toàn bằng code canvas 2D. Không file ảnh, không thư viện ngoài. Xem thử, chỉnh màu/tốc độ/cường độ, bấm Copy code, dán vào game của bạn.**

Gallery chạy trực tiếp (GitHub Pages): https://dhcachua.github.io/cardfx/

Bạn đã có game thẻ bài nhưng thẻ còn đứng yên? CardFX cho thẻ của bạn phát sáng khi hiếm, cháy khi trúng lửa, rung khi ăn đòn, lật mở khi rút bài. Mỗi hiệu ứng là một hàm JavaScript độc lập: dán vào game canvas 2D của bạn, gọi mỗi khung hình với kích thước thẻ của bạn là chạy.

## 12 hiệu ứng

| Hiệu ứng | Mô tả |
| --- | --- |
| `rare-glow` | Thẻ hiếm phát sáng viền xanh, tia lấp lánh bay lên. |
| `legendary-aura` | Hào quang vàng huyền thoại, tia sáng xoay, hạt vàng. |
| `burn` | Lửa cháy từ đáy thẻ, tàn lửa và khói ám. |
| `freeze` | Đóng băng: sương giá, tinh thể băng, tuyết rơi. |
| `lightning-strike` | Sét đánh xuống thẻ theo nhịp kèm chớp sáng. |
| `heal-sparkle` | Hồi máu: dấu cộng xanh bay lên, lấp lánh. |
| `poison-drip` | Trúng độc: bong bóng tím nổi, giọt độc chảy. |
| `shield-up` | Khiên năng lượng lục giác bao quanh thẻ. |
| `card-flip` | Lật thẻ mở bài: mặt sau hoa văn, mặt trước sáng. |
| `summon-portal` | Cổng triệu hồi xoáy, hạt sáng hút vào tâm. |
| `damage-shake` | Ăn đòn: thẻ rung, chớp đỏ, số sát thương bay. |
| `level-up` | Lên cấp: cột sáng dựng đứng, sao bay, chữ hiện. |

## Cách dùng

1. Mở gallery, chọn hiệu ứng bạn thích.
2. Chỉnh màu chính, tốc độ (0.25×–2×) và cường độ (0.25×–2×) cho hợp game của bạn.
3. Bấm **Copy code**. Đoạn code chép được là một hàm độc lập kèm đúng thông số bạn đang chọn.
4. Dán hàm vào game của bạn và gọi mỗi khung hình:

```js
fxRareGlow(ctx, cardWidth, cardHeight, timeInSeconds, {"color":"#5ab4ff","speed":1,"intensity":1});
```

Trong đó `ctx` là canvas 2D context vẽ phủ lên thẻ, `cardWidth`/`cardHeight` là kích thước thẻ của bạn, `timeInSeconds` là đồng hồ chạy liên tục của game. Thông số `opts` gồm `color` (màu chính, dạng `#rrggbb`), `speed` (tốc độ) và `intensity` (cường độ hạt/độ đậm) — cả ba đều tùy chọn, bỏ trống thì dùng mặc định gốc của hiệu ứng.

Gallery chỉ chạy hoạt ảnh của những thẻ đang xuất hiện trên màn hình để tiết kiệm tài nguyên điện thoại. Nút Copy chỉ báo thành công khi thực sự sao chép được; nếu trình duyệt chặn, gallery mở hộp chứa code để bạn chép tay.

## Giấy phép

MIT — dùng tự do, kể cả game thương mại. Ghi nguồn CardFX của Dhcachua nếu tiện, cảm ơn bạn.

Tác giả: [Dhcachua](https://github.com/Dhcachua)

---

# CardFX — Card Effects in Code

**12 card-game effects drawn entirely in canvas 2D code. No image files, no dependencies. Preview, tweak color/speed/intensity, hit Copy code, paste into your game.**

Live gallery (GitHub Pages): https://dhcachua.github.io/cardfx/

Already built a card game but your cards sit still? CardFX makes them glow when rare, burn when hit by fire, shake when damaged, and flip when drawn. Every effect is a standalone JavaScript function: paste it into your canvas 2D game and call it each frame with your card size.

## The 12 effects

| Effect | Description |
| --- | --- |
| `rare-glow` | Rare card rim glow with rising sparkles. |
| `legendary-aura` | Golden legendary aura, rotating rays, gold motes. |
| `burn` | Flames licking up the card, embers and smoke. |
| `freeze` | Frozen over: frost, ice crystals, falling snow. |
| `lightning-strike` | A lightning bolt strikes the card on a beat. |
| `heal-sparkle` | Healing: green crosses float up with sparkles. |
| `poison-drip` | Poisoned: purple bubbles and dripping venom. |
| `shield-up` | A hexagonal energy shield wraps the card. |
| `card-flip` | Card flip reveal: patterned back, bright face. |
| `summon-portal` | A swirling summon portal pulling light inward. |
| `damage-shake` | Taking a hit: shake, red flash, damage number. |
| `level-up` | Level up: pillar of light, stars, banner text. |

## How to use

1. Open the gallery and pick an effect.
2. Tweak the main color, speed (0.25×–2×), and intensity (0.25×–2×) to fit your game.
3. Hit **Copy code**. You get a standalone function carrying exactly the settings you chose.
4. Paste it into your game and call it every frame:

```js
fxRareGlow(ctx, cardWidth, cardHeight, timeInSeconds, {"color":"#5ab4ff","speed":1,"intensity":1});
```

Here `ctx` is the 2D context drawn over your card, `cardWidth`/`cardHeight` are your card's size, and `timeInSeconds` is your game's running clock. The `opts` object takes `color` (main color, `#rrggbb`), `speed`, and `intensity` (particle count/strength) — all optional; omit them for the effect's original defaults.

The gallery only animates cards currently on screen to save phone resources. The Copy button only reports success when the copy really worked; if the browser blocks it, the gallery opens a box with the code for manual copying.

## License

MIT — free to use, including in commercial games. A credit to CardFX by Dhcachua is appreciated.

Author: [Dhcachua](https://github.com/Dhcachua)
