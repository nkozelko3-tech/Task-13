50 Смешанных задач

1-10

<img width="1917" height="966" alt="image" src="https://github.com/user-attachments/assets/cabcb86f-095c-4b87-8ab5-d36ded2c6d6b" />

<img width="1883" height="930" alt="image" src="https://github.com/user-attachments/assets/bb1a20bd-fef9-42d4-bbea-942931d916f0" />

import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

// 0. Демо-экран: собираем все виджеты в один список

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: Colors.indigo, useMaterial3: true),
      home: const DemoScreen(),
    );
  }
}

class DemoScreen extends StatelessWidget {
  const DemoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Блок 1: StatelessWidget')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: const [
          _Section('1. Визитка специалиста'),
          SpecialistCard(
            name: 'Анна Смирнова',
            role: 'Senior Flutter Developer',
            initials: 'АС',
          ),
          _Section('2. Плитка характеристик товара'),
          Card(
            child: Column(
              children: [
                SpecTile(icon: Icons.bolt, label: 'Мощность', value: '2500 Вт'),
                SpecTile(icon: Icons.water_drop, label: 'Объём бака', value: '1.5 л'),
                SpecTile(icon: Icons.scale, label: 'Вес', value: '3.2 кг'),
              ],
            ),
          ),
          _Section('3. Рейтинг звёздами'),
          StarRating(rating: 4.5),
          StarRating(rating: 2.7),
          _Section('4. Бейдж статуса заказа'),
          OrderStatusBadge(status: OrderStatus.delivered),
          SizedBox(height: 8),
          OrderStatusBadge(status: OrderStatus.inProgress),
          SizedBox(height: 8),
          OrderStatusBadge(status: OrderStatus.cancelled),
          _Section('5. Индикатор прогресса с процентами'),
          ProgressWithPercent(value: 0.68),
          _Section('6. Цитата с декоративной линией'),
          QuoteBlock(
            text: 'Простота — высшая ступень изысканности.',
            author: 'Леонардо да Винчи',
          ),
          _Section('7. Карточка баланса'),
          BankCard(balance: '128 450,50 ₽', maskedNumber: '•••• •••• •••• 4276'),
          _Section('8. Элемент настроек с переключателем'),
          SettingsTile(
            icon: Icons.dark_mode,
            title: 'Тёмная тема',
            action: Switch(value: true, onChanged: null),
          ),
          SettingsTile(
            icon: Icons.notifications,
            title: 'Уведомления',
            action: Switch(value: false, onChanged: null),
          ),
          _Section('9. Тег категории со счётчиком'),
          Wrap(
            spacing: 8,
            runSpacing: 8,
            children: const [
              CategoryTag(label: 'Смартфоны', count: 42),
              CategoryTag(label: 'Ноутбуки', count: 17),
              CategoryTag(label: 'Часы', count: 203),
            ],
          ),
          _Section('10. Пустая выдача'),
          EmptyState(
            onReset: () => debugPrint('Фильтр сброшен'),
          ),
        ],
      ),
    );
  }
}

class _Section extends StatelessWidget {
  final String title;
  const _Section(this.title);

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(top: 24, bottom: 8),
      child: Text(
        title,
        style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
      ),
    );
  }
}

// 1. Визитка специалиста

class SpecialistCard extends StatelessWidget {
  final String name;
  final String role;
  final String initials;

  const SpecialistCard({
    super.key,
    required this.name,
    required this.role,
    required this.initials,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 2,
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Row(
          children: [
            CircleAvatar(
              radius: 28,
              backgroundColor: Colors.indigo.shade100,
              child: Text(
                initials,
                style: const TextStyle(
                  fontSize: 18,
                  fontWeight: FontWeight.bold,
                  color: Colors.indigo,
                ),
              ),
            ),
            const SizedBox(width: 16),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    name,
                    style: Theme.of(context).textTheme.titleMedium,
                  ),
                  const SizedBox(height: 4),
                  Container(
                    padding: const EdgeInsets.symmetric(
                      horizontal: 8,
                      vertical: 2,
                    ),
                    decoration: BoxDecoration(
                      color: Colors.indigo.shade50,
                      borderRadius: BorderRadius.circular(6),
                    ),
                    child: Text(
                      role,
                      style: TextStyle(
                        fontSize: 12,
                        color: Colors.indigo.shade700,
                        fontWeight: FontWeight.w600,
                      ),
                    ),
                  ),
                ],
              ),
            ),
            IconButton.filled(
              onPressed: () => debugPrint('Связаться с $name'),
              icon: const Icon(Icons.chat_bubble_outline),
            ),
          ],
        ),
      ),
    );
  }
}

// 2. Плитка характеристик товара

class SpecTile extends StatelessWidget {
  final IconData icon;
  final String label;
  final String value;

  const SpecTile({
    super.key,
    required this.icon,
    required this.label,
    required this.value,
  });

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
      child: Row(
        children: [
          Icon(icon, size: 22, color: Colors.indigo),
          const SizedBox(width: 12),
          Expanded(child: Text(label, style: const TextStyle(color: Colors.grey))),
          Text(value, style: const TextStyle(fontWeight: FontWeight.w600)),
        ],
      ),
    );
  }
}

// 3. Рейтинг звёздами

class StarRating extends StatelessWidget {
  final double rating; // от 0 до 5
  final double size;

  const StarRating({super.key, this.rating = 4.5, this.size = 28});

  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: List.generate(5, (i) {
        final filled = rating - i;
        IconData icon;
        if (filled >= 1) {
          icon = Icons.star;
        } else if (filled >= 0.5) {
          icon = Icons.star_half;
        } else {
          icon = Icons.star_border;
        }
        return Icon(icon, size: size, color: Colors.amber);
      }),
    );
  }
}

// 4. Бейдж статуса заказа

enum OrderStatus { delivered, inProgress, cancelled }

class OrderStatusBadge extends StatelessWidget {
  final OrderStatus status;

  const OrderStatusBadge({super.key, required this.status});

  Color get _color => switch (status) {
        OrderStatus.delivered => Colors.green,
        OrderStatus.inProgress => Colors.orange,
        OrderStatus.cancelled => Colors.red,
      };

  String get _label => switch (status) {
        OrderStatus.delivered => 'Доставлен',
        OrderStatus.inProgress => 'В пути',
        OrderStatus.cancelled => 'Отменён',
      };

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Container(
        padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
        decoration: BoxDecoration(
          color: _color.withOpacity(0.15),
          borderRadius: BorderRadius.circular(20),
        ),
        child: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            Container(
              width: 8,
              height: 8,
              decoration: BoxDecoration(
                color: _color,
                shape: BoxShape.circle,
              ),
            ),
            const SizedBox(width: 8),
            Text(
              _label,
              style: TextStyle(
                color: _color,
                fontWeight: FontWeight.bold,
                fontSize: 13,
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// 5. Индикатор прогресса с процентами

class ProgressWithPercent extends StatelessWidget {
  /// Значение от 0.0 до 1.0
  final double value;

  const ProgressWithPercent({super.key, required this.value});

  @override
  Widget build(BuildContext context) {
    final percent = (value * 100).round();
    return Center(
      child: Container(
        width: 280,
        height: 26,
        decoration: BoxDecoration(
          color: Colors.grey.shade300,
          borderRadius: BorderRadius.circular(13),
        ),
        child: Stack(
          children: [
            FractionallySizedBox(
              widthFactor: value.clamp(0.0, 1.0),
              child: Container(
                decoration: BoxDecoration(
                  color: Colors.indigo,
                  borderRadius: BorderRadius.circular(13),
                ),
              ),
            ),
            Center(
              child: Text(
                '$percent%',
                style: TextStyle(
                  color: value > 0.15 ? Colors.white : Colors.black87,
                  fontWeight: FontWeight.bold,
                  fontSize: 13,
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// 6. Цитата с декоративной линией

class QuoteBlock extends StatelessWidget {
  final String text;
  final String? author;

  const QuoteBlock({super.key, required this.text, this.author});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
      decoration: BoxDecoration(
        color: Colors.grey.shade50,
        border: const Border(
          left: BorderSide(color: Colors.indigo, width: 4),
        ),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            '«$text»',
            style: const TextStyle(
              fontStyle: FontStyle.italic,
              fontSize: 15,
              height: 1.4,
            ),
          ),
          if (author != null) ...[
            const SizedBox(height: 6),
            Text(
              '— $author',
              style: TextStyle(fontSize: 13, color: Colors.grey.shade700),
            ),
          ],
        ],
      ),
    );
  }
}

// 7. Карточка баланса

class BankCard extends StatelessWidget {
  final String balance;
  final String maskedNumber;

  const BankCard({
    super.key,
    required this.balance,
    required this.maskedNumber,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(20),
      decoration: BoxDecoration(
        gradient: const LinearGradient(
          begin: Alignment.topLeft,
          end: Alignment.bottomRight,
          colors: [Color(0xFF3F51B5), Color(0xFF1A237E)],
        ),
        borderRadius: BorderRadius.circular(16),
        boxShadow: const [
          BoxShadow(
            color: Colors.black26,
            blurRadius: 8,
            offset: Offset(0, 4),
          ),
        ],
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              const Text(
                'Дебетовая карта',
                style: TextStyle(color: Colors.white70, fontSize: 13),
              ),
              Icon(Icons.credit_card, color: Colors.white.withOpacity(0.8)),
            ],
          ),
          const SizedBox(height: 16),
          Text(
            balance,
            style: const TextStyle(
              color: Colors.white,
              fontSize: 26,
              fontWeight: FontWeight.bold,
            ),
          ),
          const SizedBox(height: 16),
          Text(
            maskedNumber,
            style: const TextStyle(
              color: Colors.white70,
              fontSize: 16,
              letterSpacing: 2,
            ),
          ),
        ],
      ),
    );
  }
}

// 8. Элемент списка настроек с переключателем

class SettingsTile extends StatelessWidget {
  final IconData icon;
  final String title;
  final Widget action;

  const SettingsTile({
    super.key,
    required this.icon,
    required this.title,
    required this.action,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.only(bottom: 8),
      child: ListTile(
        leading: Icon(icon, color: Colors.indigo),
        title: Text(title),
        trailing: action,
      ),
    );
  }
}

// 9. Тег категории со счётчиком

class CategoryTag extends StatelessWidget {
  final String label;
  final int count;

  const CategoryTag({super.key, required this.label, required this.count});

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: () => debugPrint('Клик: $label ($count)'),
      borderRadius: BorderRadius.circular(20),
      child: Container(
        padding: const EdgeInsets.only(left: 14, right: 6, top: 6, bottom: 6),
        decoration: BoxDecoration(
          color: Colors.indigo.shade50,
          borderRadius: BorderRadius.circular(20),
          border: Border.all(color: Colors.indigo.shade200),
        ),
        child: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(
              label,
              style: const TextStyle(
                color: Colors.indigo,
                fontWeight: FontWeight.w600,
              ),
            ),
            const SizedBox(width: 8),
            CircleAvatar(
              radius: 11,
              backgroundColor: Colors.grey.shade300,
              child: Text(
                '$count',
                style: const TextStyle(fontSize: 11, color: Colors.black87),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// 10. Экран пустой выдачи

class EmptyState extends StatelessWidget {
  final VoidCallback onReset;

  const EmptyState({super.key, required this.onReset});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 24),
      child: Column(
        children: [
         Icon(Icons.search_off, size: 72, color: Colors.grey.shade400),
          const SizedBox(height: 12),
          const Text(
            'Ничего не найдено',
            style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
          ),
          const SizedBox(height: 4),
          Text(
            'Попробуйте изменить параметры фильтра',
            style: TextStyle(color: Colors.grey.shade600),
          ),
          const SizedBox(height: 16),
          OutlinedButton.icon(
            onPressed: onReset,
            icon: const Icon(Icons.refresh),
            label: const Text('Сбросить фильтр'),
          ),
        ],
      ),
    );
  }
}


11-20

<img width="1905" height="946" alt="image" src="https://github.com/user-attachments/assets/a0cf7f28-76b0-4260-80eb-c742ea8d4529" />

<img width="1885" height="905" alt="image" src="https://github.com/user-attachments/assets/7980c467-b1a3-41f1-8810-769bba2f0e88" />

import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

// 0. Демо-экран

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: Colors.indigo, useMaterial3: true),
      home: const DemoScreen(),
    );
  }
}

class DemoScreen extends StatelessWidget {
  const DemoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Блок 2: StatefulWidget')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: const [
          _Section('11. Кнопка-лайк'),
          Center(child: LikeButton()),
          _Section('12. Секундомер тренировки'),
          StopwatchScreen(),
          _Section('13. Аккордеон'),
          AccordionTile(
            title: 'Условия доставки',
            body: 'Доставка осуществляется в течение 1–3 рабочих дней. '
                'При заказе от 5000 ₽ — бесплатно.',
          ),
          _Section('14. Маска телефона'),
          PhoneField(),
          _Section('15. Жизненный цикл приложения'),
          LifecycleObserverWidget(),
          _Section('16. Счётчик символов'),
          ReviewField(maxLength: 200),
          _Section('17. Кастомный переключатель вкладок'),
          CustomTabSwitcher(
            tabs: const ['Каталог', 'Корзина', 'Профиль'],
          ),
          _Section('18. Ползунок громкости'),
          VolumeSlider(),
          _Section('19. Видимость пароля'),
          PasswordField(),
          _Section('20. Автопереход фокуса (SMS-код)'),
          SmsCodeFields(length: 4),
        ],
      ),
    );
  }
}

class _Section extends StatelessWidget {
  final String title;
  const _Section(this.title);

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(top: 28, bottom: 8),
      child: Text(
        title,
        style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
      ),
    );
  }
}

// 11. Кнопка-лайк: цвет + анимация масштаба

class LikeButton extends StatefulWidget {
  const LikeButton({super.key});

  @override
  State<LikeButton> createState() => _LikeButtonState();
}

class _LikeButtonState extends State<LikeButton>
    with SingleTickerProviderStateMixin {
  bool _liked = false;
  late final AnimationController _controller;
  late final Animation<double> _scale;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 300),
    );
    // Пружинный эффект: «выпрыгивание» и возврат к 1.0
    _scale = TweenSequence<double>([
      TweenSequenceItem(tween: Tween(begin: 1.0, end: 1.4), weight: 40),
      TweenSequenceItem(tween: Tween(begin: 1.4, end: 1.0), weight: 60),
    ]).animate(CurvedAnimation(parent: _controller, curve: Curves.easeOut));
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  void _toggle() {
    setState(() => _liked = !_liked);
    _controller.forward(from: 0);
  }

  @override
  Widget build(BuildContext context) {
    return ScaleTransition(
      scale: _scale,
      child: IconButton(
        onPressed: _toggle,
        iconSize: 40,
        icon: Icon(
          _liked ? Icons.favorite : Icons.favorite_border,
          color: _liked ? Colors.red : Colors.grey,
        ),
      ),
    );
  }
}

// 12. Секундомер с контролем таймера в dispose()

class StopwatchScreen extends StatefulWidget {
  const StopwatchScreen({super.key});

  @override
  State<StopwatchScreen> createState() => _StopwatchScreenState();
}

class _StopwatchScreenState extends State<StopwatchScreen> {
  Timer? _timer;
  int _seconds = 0;
  bool _running = false;

  void _start() {
    if (_running) return;
    setState(() => _running = true);
    _timer = Timer.periodic(const Duration(seconds: 1), (_) {
      setState(() => _seconds++);
    });
  }

  void _pause() {
    _timer?.cancel();
    setState(() => _running = false);
  }

  void _reset() {
    _timer?.cancel();
    setState(() {
      _running = false;
      _seconds = 0;
    });
  }

  String get _time {
    final m = (_seconds ~/ 60).toString().padLeft(2, '0');
    final s = (_seconds % 60).toString().padLeft(2, '0');
    return '$m:$s';
  }

  @override
  void dispose() {
    _timer?.cancel(); // обязательная отмена, иначе утечка
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            Text(
              _time,
              style: const TextStyle(
                fontSize: 48,
                fontWeight: FontWeight.bold,
                fontFeatures: [FontFeature.tabularFigures()],
              ),
            ),
            const SizedBox(height: 12),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                FilledButton(
                  onPressed: _running ? null : _start,
                  child: const Text('Старт'),
                ),
                const SizedBox(width: 8),
                OutlinedButton(
                  onPressed: _running ? _pause : null,
                  child: const Text('Пауза'),
                ),
                const SizedBox(width: 8),
                OutlinedButton(onPressed: _reset, child: const Text('Сброс')),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

// 13. Аккордеон: плавное раскрытие через AnimatedCrossFade

class AccordionTile extends StatefulWidget {
  final String title;
  final String body;

  const AccordionTile({super.key, required this.title, required this.body});

  @override
  State<AccordionTile> createState() => _AccordionTileState();
}

class _AccordionTileState extends State<AccordionTile> {
  bool _expanded = false;

  @override
  Widget build(BuildContext context) {
    return Card(
      child: InkWell(
        borderRadius: BorderRadius.circular(12),
        onTap: () => setState(() => _expanded = !_expanded),
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Row(
                children: [
                  Expanded(
                    child: Text(
                      widget.title,
                      style: const TextStyle(fontWeight: FontWeight.w600),
                    ),
                  ),
                  AnimatedRotation(
                    turns: _expanded ? 0.5 : 0,
                    duration: const Duration(milliseconds: 250),
                    child: const Icon(Icons.expand_more),
                  ),
                ],
              ),
              AnimatedCrossFade(
                duration: const Duration(milliseconds: 250),
                sizeCurve: Curves.easeInOut,
                crossFadeState: _expanded
                    ? CrossFadeState.showSecond
                    : CrossFadeState.showFirst,
                firstChild: const SizedBox(width: double.infinity),
                secondChild: Padding(
                  padding: const EdgeInsets.only(top: 8),
                  child: Text(
                    widget.body,
                    style: TextStyle(color: Colors.grey.shade700, height: 1.4),
                  ),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// 14. Маска телефона через слушателя TextEditingController

class PhoneField extends StatefulWidget {
  const PhoneField({super.key});

  @override
  State<PhoneField> createState() => _PhoneFieldState();
}

class _PhoneFieldState extends State<PhoneField> {
  final _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    _controller.text = '+7 (';
    _controller.addListener(_format);
  }

  void _format() {
    final text = _controller.text;

    // Реакция на удаление: если стёрли до шаблона — восстанавливаем префикс
    if (text.isEmpty) {
      _controller.value = const TextEditingValue(text: '+7 (');
      return;
    }
    if (text.length < 4 && text != '+7 ('.substring(0, text.length)) {
      _controller.value = TextEditingValue(text: '+7 (');
      return;
    }

    final digits = text.replaceAll(RegExp(r'\D'), '');
    final limited = digits.take(11); // 7 + 10 цифр номера

    final buffer = StringBuffer();
    if (limited.isNotEmpty) buffer.write(limited.first == '8' ? '7' : limited.first);
    if (limited.length >= 2) buffer.write(limited.substring(1, limited.length < 4 ? limited.length : 4));
    if (limited.length > 4) buffer.write(') ');
    if (limited.length > 4) buffer.write(limited.substring(4, limited.length < 7 ? limited.length : 7));
    if (limited.length > 7) buffer.write('-');
    if (limited.length > 7) buffer.write(limited.substring(7, limited.length < 9 ? limited.length : 9));
    if (limited.length > 9) buffer.write('-');
    if (limited.length > 9) buffer.write(limited.substring(9));

    final formatted = buffer.toString();
    if (formatted != text) {
      _controller.value = TextEditingValue(
        text: formatted,
        selection: TextSelection.collapsed(offset: formatted.length),
      );
    }
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return TextField(
      controller: _controller,
      keyboardType: TextInputType.phone,
      decoration: const InputDecoration(
        labelText: 'Телефон',
        border: OutlineInputBorder(),
        hintText: '+7 (999) 123-45-67',
      ),
    );
  }
}

// 15. Подписка на жизненный цикл приложения

class LifecycleObserverWidget extends StatefulWidget {
  const LifecycleObserverWidget({super.key});

  @override
  State<LifecycleObserverWidget> createState() =>
      _LifecycleObserverWidgetState();
}

class _LifecycleObserverWidgetState extends State<LifecycleObserverWidget>
    with WidgetsBindingObserver {
  AppLifecycleState? _lastState;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    setState(() => _lastState = state);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this); // обязательная отписка
    super.dispose();
  }

  String get _label => switch (_lastState) {
        AppLifecycleState.resumed => 'resumed — на экране',
        AppLifecycleState.paused => 'paused — свернуто',
        AppLifecycleState.inactive => 'inactive — переход',
        AppLifecycleState.hidden => 'hidden — скрыто',
        AppLifecycleState.detached => 'detached — закрывается',
        null => 'Событий ещё не было',
      };

  @override
  Widget build(BuildContext context) {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: Colors.indigo.shade50,
        borderRadius: BorderRadius.circular(12),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          const Text(
            'Сверните и разверните DartPad/окно:',
            style: TextStyle(color: Colors.grey),
          ),
          const SizedBox(height: 4),
          Text(_label, style: const TextStyle(fontWeight: FontWeight.bold)),
        ],
      ),
    );
  }
}

// 16. Счётчик оставшихся символов

class ReviewField extends StatefulWidget {
  final int maxLength;

  const ReviewField({super.key, required this.maxLength});

  @override
  State<ReviewField> createState() => _ReviewFieldState();
}

class _ReviewFieldState extends State<ReviewField> {
  final _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    _controller.addListener(() => setState(() {}));
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final remaining = widget.maxLength - _controller.text.length;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        TextField(
          controller: _controller,
          maxLength: widget.maxLength,
          maxLines: 3,
          decoration: const InputDecoration(
            labelText: 'Ваш отзыв',
            border: OutlineInputBorder(),
          ),
        ),
        const SizedBox(height: 4),
        Text(
          'Осталось $remaining из ${widget.maxLength}',
          style: TextStyle(
            fontSize: 12,
            color: remaining <= 20 ? Colors.red : Colors.grey,
          ),
        ),
      ],
    );
  }
}

// 17. Кастомный переключатель вкладок

class CustomTabSwitcher extends StatefulWidget {
  final List<String> tabs;

  const CustomTabSwitcher({super.key, required this.tabs});

  @override
  State<CustomTabSwitcher> createState() => _CustomTabSwitcherState();
}

class _CustomTabSwitcherState extends State<CustomTabSwitcher> {
  int _selected = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Container(
          decoration: BoxDecoration(
            color: Colors.grey.shade200,
            borderRadius: BorderRadius.circular(12),
          ),
          child: Row(
            children: List.generate(widget.tabs.length, (i) {
              final selected = i == _selected;
              return Expanded(
                child: GestureDetector(
                  onTap: () => setState(() => _selected = i),
                  child: AnimatedContainer(
                    duration: const Duration(milliseconds: 250),
                    curve: Curves.easeInOut,
                    padding: const EdgeInsets.symmetric(vertical: 12),
                    decoration: BoxDecoration(
                      color: selected ? Colors.indigo : Colors.transparent,
                      borderRadius: BorderRadius.circular(12),
                    ),
                    child: Text(
                      widget.tabs[i],
                      textAlign: TextAlign.center,
                      style: TextStyle(
                        color: selected ? Colors.white : Colors.black87,
                        fontWeight:
                            selected ? FontWeight.bold : FontWeight.normal,
                      ),
                    ),
                  ),
                ),
              );
            }),
          ),
        ),
        const SizedBox(height: 12),
        AnimatedSwitcher(
          duration: const Duration(milliseconds: 250),
          child: Text(
            'Контент вкладки: ${widget.tabs[_selected]}',
            key: ValueKey(_selected),
            style: const TextStyle(color: Colors.grey),
          ),
        ),
      ],
    );
  }
}

// 18. Ползунок громкости со сменой иконки

class VolumeSlider extends StatefulWidget {
  const VolumeSlider({super.key});

  @override
  State<VolumeSlider> createState() => _VolumeSliderState();
}

class _VolumeSliderState extends State<VolumeSlider> {
  double _volume = 0.4;

  IconData get _icon {
    if (_volume == 0) return Icons.volume_off;
    if (_volume < 0.5) return Icons.volume_down;
    return Icons.volume_up;
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Icon(_icon, color: Colors.indigo),
        Expanded(
          child: Slider(
            value: _volume,
            onChanged: (v) => setState(() => _volume = v),
          ),
        ),
        Text('${(_volume * 100).round()}%'),
      ],
    );
  }
}

// 19. Переключатель видимости пароля

class PasswordField extends StatefulWidget {
  const PasswordField({super.key});

  @override
  State<PasswordField> createState() => _PasswordFieldState();
}

class _PasswordFieldState extends State<PasswordField> {
  bool _obscure = true;

  @override
  Widget build(BuildContext context) {
    return TextField(
      obscureText: _obscure,
      decoration: InputDecoration(
        labelText: 'Пароль',
        border: const OutlineInputBorder(),
        suffixIcon: IconButton(
          icon: Icon(
            _obscure ? Icons.visibility_off : Icons.visibility,
            color: Colors.grey,
          ),
          onPressed: () => setState(() => _obscure = !_obscure),
        ),
      ),
    );
  }
}

// 20. SMS-код: автопереход фокуса между полями

class SmsCodeFields extends StatefulWidget {
  final int length;

  const SmsCodeFields({super.key, required this.length});

  @override
  State<SmsCodeFields> createState() => _SmsCodeFieldsState();
}

class _SmsCodeFieldsState extends State<SmsCodeFields> {
  late final List<TextEditingController> _controllers;
  late final List<FocusNode> _focusNodes;

  @override
  void initState() {
    super.initState();
    _controllers =
        List.generate(widget.length, (_) => TextEditingController());
    _focusNodes = List.generate(widget.length, (_) => FocusNode());
  }

  @override
  void dispose() {
    for (final c in _controllers) {
      c.dispose();
    }
    for (final f in _focusNodes) {
      f.dispose();
    }
    super.dispose();
  }

  void _onChanged(int index, String value) {
    if (value.length == 1 && index < widget.length - 1) {
      _focusNodes[index + 1].requestFocus();
    }
    // Полный код введён
    final code = _controllers.map((c) => c.text).join();
    if (code.length == widget.length && !code.contains(' ')) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Код введён: $code')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: List.generate(widget.length, (i) {
        return Container(
          width: 56,
          margin: const EdgeInsets.symmetric(horizontal: 6),
          child: TextField(
            controller: _controllers[i],
            focusNode: _focusNodes[i],
            textAlign: TextAlign.center,
            keyboardType: TextInputType.number,
            maxLength: 1,
            decoration: const InputDecoration(counterText: ''),
            onChanged: (v) => _onChanged(i, v),
          ),
        );
      }),
    );
  }
}

21-30

<img width="1852" height="919" alt="image" src="https://github.com/user-attachments/assets/c5db959e-e5f0-47ca-91a0-755b12297ce8" />

<img width="1907" height="929" alt="image" src="https://github.com/user-attachments/assets/4c0e0bd4-c83a-41ad-9893-e657672cf3f3" />

import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

// 0. Приложение с переключателем темы (для пункта 24)

class MyApp extends StatefulWidget {
  const MyApp({super.key});

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  ThemeMode _mode = ThemeMode.light;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      themeMode: _mode,
      theme: ThemeData(colorSchemeSeed: Colors.indigo, useMaterial3: true),
      darkTheme:
          ThemeData(colorSchemeSeed: Colors.indigo, useMaterial3: true, brightness: Brightness.dark),
      home: DemoScreen(
        isDark: _mode == ThemeMode.dark,
        onToggleTheme: () =>
            setState(() => _mode = _mode == ThemeMode.dark ? ThemeMode.light : ThemeMode.dark),
      ),
    );
  }
}

class DemoScreen extends StatefulWidget {
  const DemoScreen({super.key, required this.isDark, required this.onToggleTheme});

  final bool isDark;
  final VoidCallback onToggleTheme;

  @override
  State<DemoScreen> createState() => _DemoScreenState();
}

class _DemoScreenState extends State<DemoScreen> {
  Color _pickedColor = Colors.teal;

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      // 27. Снятие фокуса по тапу на свободную область
      onTap: () => FocusScope.of(context).unfocus(),
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Блок 3: Контекст и утилиты'),
          actions: [
            IconButton(
              tooltip: 'Переключить тему',
              onPressed: widget.onToggleTheme,
              icon: Icon(widget.isDark ? Icons.light_mode : Icons.dark_mode),
            ),
          ],
        ),
        body: ListView(
          padding: const EdgeInsets.all(16),
          children: [
            const _Section('21. Адаптивный размер шрифта'),
            const AdaptiveTitle(text: 'Заголовок 5% ширины экрана'),

            const _Section('22. Диалог подтверждения'),
            Center(
              child: FilledButton(
                onPressed: () async {
                  final result = await showConfirmDialog(context);
                  if (context.mounted) {
                    ScaffoldMessenger.of(context).showSnackBar(
                      SnackBar(content: Text('Ответ: $result')),
                    );
                  }
                },
                child: const Text('Открыть диалог'),
              ),
            ),

            const _Section('23. SnackBar с кнопкой Undo'),
            Center(
              child: FilledButton.tonal(
                onPressed: () {
                  ScaffoldMessenger.of(context).hideCurrentSnackBar();
                  ScaffoldMessenger.of(context).showSnackBar(
                    SnackBar(
                      content: const Text('Файл удалён'),
                      duration: const Duration(seconds: 4),
                      action: SnackBarAction(
                        label: 'Отменить действие',
                        onPressed: () =>
                            debugPrint('Действие отменено пользователем'),
                      ),
                    ),
                  );
                },
                child: const Text('Удалить файл'),
              ),
            ),

            const _Section('24. Проверка тёмной темы'),
            // Яркость платформы через контекст:
            Builder(builder: (context) {
              final dark = MediaQuery.platformBrightnessOf(context) ==
                      Brightness.dark ||
                  widget.isDark;
              return Text(
                dark ? 'Активна темная тема' : 'Активна светлая тема',
                style: TextStyle(
                  fontWeight: FontWeight.bold,
                  color: dark ? Colors.amber : Colors.indigo,
                ),
              );
            }),

            const _Section('25. Глубокий поиск формы (FormState)'),
            Form(
              key: GlobalKey<FormState>(),
              child: Card(
                child: Padding(
                  padding: const EdgeInsets.all(16),
                  child: Column(
                    children: const [
                      TextField(
                        decoration: InputDecoration(labelText: 'Имя'),
                      ),
                      SizedBox(height: 8),
                      TextField(
                        decoration: InputDecoration(labelText: 'Email'),
                      ),
                      SizedBox(height: 8),
                      // Вложенный виджет достанет форму сам, без колбэков
                      ResetButton(),
                    ],
                  ),
                ),
              ),
            ),

            const _Section('26. Отступ статус-бара (Notch)'),
            Builder(builder: (context) {
              final top = MediaQuery.paddingOf(context).top;
              return Text(
                'Высота верхнего отступа: $top логических пикселей',
                style: const TextStyle(fontWeight: FontWeight.w600),
              );
            }),

            const _Section('27. Закрытие клавиатуры'),
            const TextField(
              decoration: InputDecoration(
                labelText: 'Нажмите вне поля, чтобы убрать клавиатуру',
                border: OutlineInputBorder(),
              ),
            ),

            const _Section('28. Аргументы маршрута'),
            Center(
              child: FilledButton.tonal(
                onPressed: () {
                  Navigator.push(
                    context,
                    MaterialPageRoute(
                      builder: (_) => const SecondScreen(),
                      settings: const RouteSettings(
                        arguments: {'id': 42, 'title': 'Товар из каталога'},
                      ),
                    ),
                  );
                },
                child: const Text('Открыть экран с аргументами'),
              ),
            ),

            const _Section('29. Диалог выбора цвета'),
            Row(
              children: [
                Container(
                  width: 48,
                  height: 48,
                  decoration: BoxDecoration(
                    color: _pickedColor,
                    shape: BoxShape.circle,
                    border: Border.all(color: Colors.grey),
                  ),
                ),
                const SizedBox(width: 12),
                FilledButton.tonal(
                  onPressed: () async {
                    final color = await showColorPickerDialog(context);
                    if (color != null) setState(() => _pickedColor = color);
                  },
                  child: const Text('Выбрать цвет'),
                ),
              ],
            ),

            const _Section('30. Локальная тема (Theme nesting)'),
            const LocalThemedCard(),
            const SizedBox(height: 32),
          ],
        ),
      ),
    );
  }
}

class _Section extends StatelessWidget {
  final String title;
  const _Section(this.title);

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(top: 28, bottom: 8),
      child: Text(
        title,
        style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
      ),
    );
  }
}

// 21. Заголовок: размер 5% от ширины экрана

class AdaptiveTitle extends StatelessWidget {
  final String text;
  const AdaptiveTitle({super.key, required this.text});

  @override
  Widget build(BuildContext context) {
    final size = MediaQuery.sizeOf(context).width * 0.05;
    return Text(
      text,
      style: TextStyle(fontSize: size, fontWeight: FontWeight.bold),
    );
  }
}

// 22. Диалог подтверждения, возвращающий Future<bool?>

Future<bool?> showConfirmDialog(BuildContext context) {
  return showDialog<bool>(
    context: context,
    builder: (context) => AlertDialog(
      title: const Text('Подтвердите действие'),
      content: const Text('Вы действительно хотите продолжить?'),
      actions: [
        TextButton(
          onPressed: () => Navigator.pop(context, false),
          child: const Text('Отмена'),
        ),
        FilledButton(
          onPressed: () => Navigator.pop(context, true),
          child: const Text('Да'),
        ),
      ],
    ),
  );
}

// 25. Вложенный виджет находит родительскую форму и сбрасывает её

class ResetButton extends StatelessWidget {
  const ResetButton({super.key});

  @override
  Widget build(BuildContext context) {
    // Form.of поднимается вверх по дереву, пока не найдёт FormState
    return ElevatedButton.icon(
      onPressed: () => Form.of(context).reset(),
      icon: const Icon(Icons.clear_all),
      label: const Text('Сбросить форму (Form.of)'),
    );
  }
}

// 28. Второй экран: читает аргументы через ModalRoute

class SecondScreen extends StatelessWidget {
  const SecondScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final args = ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;
    return Scaffold(
      appBar: AppBar(title: Text(args['title'] as String)),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('ID товара: ${args['id']}',
                style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
            const SizedBox(height: 12),
            FilledButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('Назад'),
            ),
          ],
        ),
      ),
    );
  }
}

// 29. Диалог возвращает выбранный цвет

Future<Color?> showColorPickerDialog(BuildContext context) {
  const colors = [Colors.teal, Colors.orange, Colors.purple, Colors.red, Colors.blue];
  return showDialog<Color>(
    context: context,
    builder: (context) => AlertDialog(
      title: const Text('Выберите цвет'),
      content: Wrap(
        spacing: 12,
        runSpacing: 12,
        children: colors
            .map(
              (c) => GestureDetector(
                onTap: () => Navigator.pop(context, c),
                child: Container(
                  width: 44,
                  height: 44,
                  decoration: BoxDecoration(
                    color: c,
                    shape: BoxShape.circle,
                    border: Border.all(color: Colors.grey),
                  ),
                ),
              ),
            )
            .toList(),
      ),
    ),
  );
}

// 30. Карточка с изолированной локальной темой

class LocalThemedCard extends StatelessWidget {
  const LocalThemedCard({super.key});

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        // Снаружи — обычная тема
        Expanded(
          child: FilledButton(
            onPressed: () {},
            child: const Text('Обычная'),
          ),
        ),
        const SizedBox(width: 12),
        Expanded(
          child: Theme(
            // Внутри карточки — своя цветовая схема: все кнопки станут зелёными
            data: Theme.of(context).copyWith(
              colorScheme: Theme.of(context)
                  .colorScheme
                  .copyWith(primary: Colors.green),
            ),
            child: FilledButton(
              onPressed: () {},
              child: const Text('Зелёная'),
            ),
          ),
        ),
      ],
    );
  }
}


31-40

<img width="1920" height="943" alt="image" src="https://github.com/user-attachments/assets/e70987b6-a8b9-40af-b3a9-2618238cca07" />

<img width="1897" height="954" alt="image" src="https://github.com/user-attachments/assets/4e9030f6-0e62-4792-a770-0e29bb782da4" />

<img width="1889" height="942" alt="image" src="https://github.com/user-attachments/assets/733f0b64-3d45-4304-a02e-b803dcad1b71" />

<img width="1920" height="965" alt="image" src="https://github.com/user-attachments/assets/0d155175-90c3-48e8-a33c-d8e49b73ca35" />

import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: Colors.indigo, useMaterial3: true),
      home: const DemoScreen(),
    );
  }
}

class DemoScreen extends StatelessWidget {
  const DemoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Блок 4: Ключи и состояние')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: const [
          _Section('31. To-Do с перестановкой (ReorderableListView)'),
          TodoReorderList(),
          _Section('32. Удаление свайпом (Dismissible)'),
          SwipeToDeleteList(),
          _Section('33. Сброс формы по кнопке'),
          ResettableForm(),
          _Section('34. Сохранение скролла между табами'),
          ScrollSaverTabs(),
          _Section('35. Анимация смены виджета (AnimatedSwitcher)'),
          IconSwitcher(),
          _Section('36. ObjectKey для сущностей каталога'),
          ObjectKeyCatalog(),
          _Section('37. Сброс калькулятора через UniqueKey'),
          CalculatorModalLauncher(),
          _Section('38. Размер отрендеренного виджета'),
          MeasureCard(),
          _Section('39. Одинаковые GlobalKey: ошибка и исправление'),
          DuplicateKeyDemo(),
          _Section('40. Перенос виджета между родителями (GlobalKey)'),
          PlayerHost(),
          SizedBox(height: 32),
        ],
      ),
    );
  }
}

class _Section extends StatelessWidget {
  final String title;
  const _Section(this.title);

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(top: 28, bottom: 8),
      child: Text(
        title,
        style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
      ),
    );
  }
}

// 31. To-Do с перетаскиванием: ReorderableListView + ValueKey

class TodoItem {
  final int id;
  final String title;
  const TodoItem(this.id, this.title);
}

class TodoReorderList extends StatefulWidget {
  const TodoReorderList({super.key});

  @override
  State<TodoReorderList> createState() => _TodoReorderListState();
}

class _TodoReorderListState extends State<TodoReorderList> {
  List<TodoItem> _tasks = const [
    TodoItem(1, 'Купить кофе'),
    TodoItem(2, 'Прочитать главу по Flutter'),
    TodoItem(3, 'Написать отчёт'),
    TodoItem(4, 'Позвонить маме'),
    TodoItem(5, 'Полить цветы'),
  ];

  void _reorder(int oldIndex, int newIndex) {
    setState(() {
      // Классическая поправка индекса после удаления
      if (oldIndex < newIndex) newIndex -= 1;
      final task = _tasks.removeAt(oldIndex);
      _tasks.insert(newIndex, task);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Card(
      child: ReorderableListView(
        shrinkWrap: true,
        padding: EdgeInsets.zero,
        physics: const NeverScrollableScrollPhysics(),
        onReorder: _reorder,
        children: [
          for (final task in _tasks)
            ListTile(
              // ValueKey по стабильному id — не по индексу и не по тексту
              key: ValueKey(task.id),
              leading: const Icon(Icons.drag_indicator),
              title: Text(task.title),
            ),
        ],
      ),
    );
  }
}

// 32. Удаление свайпом: Dismissible + уникальный ключ

class ShopItem {
  final int id;
  final String name;
  const ShopItem(this.id, this.name);
}

class SwipeToDeleteList extends StatefulWidget {
  const SwipeToDeleteList({super.key});

  @override
  State<SwipeToDeleteList> createState() => _SwipeToDeleteListState();
}

class _SwipeToDeleteListState extends State<SwipeToDeleteList> {
  List<ShopItem> _items = const [
    ShopItem(1, 'Молоко'),
    ShopItem(2, 'Хлеб'),
    ShopItem(3, 'Сыр'),
    ShopItem(4, 'Яблоки'),
  ];

  @override
  Widget build(BuildContext context) {
    if (_items.isEmpty) {
      return const Center(child: Text('Список пуст'));
    }
    return Column(
      children: [
        for (final item in _items)
          Dismissible(
            // Ключ обязан быть уникальным и стабильным — иначе Flutter путает элементы
            key: ValueKey(item.id),
            direction: DismissDirection.endToStart,
            background: Container(
              color: Colors.red,
              alignment: Alignment.centerRight,
              padding: const EdgeInsets.only(right: 16),
              child: const Icon(Icons.delete, color: Colors.white),
            ),
            onDismissed: (_) {
              setState(() => _items.remove(item));
              ScaffoldMessenger.of(context).showSnackBar(
                SnackBar(content: Text('"${item.name}" удалено')),
              );
            },
            child: Card(
              margin: const EdgeInsets.only(bottom: 8),
              child: ListTile(title: Text(item.name)),
            ),
          ),
      ],
    );
  }
}

// 33. Сброс 5 полей одним кликом: GlobalKey<FormState>

class ResettableForm extends StatefulWidget {
  const ResettableForm({super.key});

  @override
  State<ResettableForm> createState() => _ResettableFormState();
}

class _ResettableFormState extends State<ResettableForm> {
  final _formKey = GlobalKey<FormState>();

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Card(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            children: [
              TextFormField(
                decoration: const InputDecoration(
                  labelText: 'Имя',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 8),
              TextFormField(
                decoration: const InputDecoration(
                  labelText: 'Email',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 8),
              TextFormField(
                decoration: const InputDecoration(
                  labelText: 'Телефон',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 8),
              TextFormField(
                decoration: const InputDecoration(
                  labelText: 'Город',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 8),
              TextFormField(
                decoration: const InputDecoration(
                  labelText: 'Комментарий',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 12),
              FilledButton.tonal(
                onPressed: () => _formKey.currentState?.reset(),
                child: const Text('Очистить все поля'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// 34. PageStorageKey: позиция скролла переживает смену таба

class ScrollSaverTabs extends StatelessWidget {
  const ScrollSaverTabs({super.key});

  Widget _list(String title, String storageKey) {
    return ListView.builder(
      // PageStorageKey сохраняет offset списка между переключениями
      key: PageStorageKey<String>(storageKey),
      itemCount: 40,
      itemBuilder: (_, i) => ListTile(title: Text('$title #$i')),
    );
  }

  @override
  Widget build(BuildContext context) {
    return DefaultTabController(
      length: 2,
      child: Card(
        child: SizedBox(
          height: 280,
          child: Column(
            children: [
              const TabBar(
                tabs: [Tab(text: 'Новости'), Tab(text: 'Статьи')],
              ),
              Expanded(
                child: TabBarView(
                  children: [
                    _list('Новость', 'news'),
                    _list('Статья', 'articles'),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// 35. AnimatedSwitcher: разные ключи запускают анимацию

class IconSwitcher extends StatefulWidget {
  const IconSwitcher({super.key});

  @override
  State<IconSwitcher> createState() => _IconSwitcherState();
}

class _IconSwitcherState extends State<IconSwitcher> {
  bool _active = false;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Center(
          child: AnimatedSwitcher(
            duration: const Duration(milliseconds: 400),
            transitionBuilder: (child, animation) => ScaleTransition(
              scale: animation,
              child: child,
            ),
            // Пока ValueKey одинаков — анимации нет. Смена ключа = анимация
            child: Icon(
              _active ? Icons.wifi : Icons.wifi_off,
              key: ValueKey(_active),
              size: 72,
              color: _active ? Colors.indigo : Colors.grey,
            ),
          ),
        ),
        const SizedBox(height: 8),
        FilledButton.tonal(
          onPressed: () => setState(() => _active = !_active),
          child: const Text('Переключить'),
        ),
      ],
    );
  }
}

// 36. ObjectKey: сущности, которые заменяются новыми экземплярами

class Product {
  final String name;
  final int price;
  final bool hasDiscount;

  const Product({
    required this.name,
    required this.price,
    required this.hasDiscount,
  });

  Product toggleDiscount() => Product(
        name: name,
        price: hasDiscount ? price : (price * 0.8).round(),
        hasDiscount: !hasDiscount,
      );
}

class ObjectKeyCatalog extends StatefulWidget {
  const ObjectKeyCatalog({super.key});

  @override
  State<ObjectKeyCatalog> createState() => _ObjectKeyCatalogState();
}

class _ObjectKeyCatalogState extends State<ObjectKeyCatalog> {
  List<Product> _products = const [
    Product(name: 'Клавиатура', price: 5900, hasDiscount: false),
    Product(name: 'Мышь', price: 2400, hasDiscount: false),
    Product(name: 'Монитор', price: 24500, hasDiscount: false),
  ];

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Column(
        children: [
          for (final product in _products)
            ListTile(
              title: Text(product.name),
              subtitle: product.hasDiscount
                  ? const Text('Скидка 20%', style: TextStyle(color: Colors.red))
                  : const Text('Обычная цена'),
              trailing: AnimatedSwitcher(
                duration: const Duration(milliseconds: 300),
                // ObjectKey сравнивает по идентичности экземпляра:
                // новый объект модели = новый ключ = анимация обновления
                child: Text(
                  '${product.price} ₽',
                  key: ObjectKey(product),
                  style: TextStyle(
                    fontWeight: FontWeight.bold,
                    color: product.hasDiscount ? Colors.red : null,
                  ),
                ),
              ),
            ),
          FilledButton.tonal(
            onPressed: () => setState(
              () => _products = [
                for (final p in _products) p.toggleDiscount()
              ],
            ),
            child: const Text('Применить / снять скидки'),
          ),
        ],
      ),
    );
  }
}

// 37. UniqueKey: пересоздание State калькулятора

class CalculatorWidget extends StatefulWidget {
  const CalculatorWidget({super.key});

  @override
  State<CalculatorWidget> createState() => _CalculatorWidgetState();
}

class _CalculatorWidgetState extends State<CalculatorWidget> {
  int _value = 0;

  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        IconButton(
          onPressed: () => setState(() => _value--),
          icon: const Icon(Icons.remove_circle_outline),
        ),
        Text(
          '$_value',
          style: const TextStyle(fontSize: 26, fontWeight: FontWeight.bold),
        ),
        IconButton(
          onPressed: () => setState(() => _value++),
          icon: const Icon(Icons.add_circle_outline),
        ),
      ],
    );
  }
}

class CalculatorModalLauncher extends StatelessWidget {
  const CalculatorModalLauncher({super.key});

  void _open(BuildContext context) {
    UniqueKey calcKey = UniqueKey();
    showDialog(
      context: context,
      builder: (dialogContext) => StatefulBuilder(
        builder: (context, setDialogState) => AlertDialog(
          title: const Text('Калькулятор'),
          content: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              CalculatorWidget(key: calcKey),
              const SizedBox(height: 8),
              Text(
                'Нажмите «Сбросить» — новый UniqueKey пересоздаст State с нуля.',
                style: TextStyle(fontSize: 12, color: Colors.grey.shade600),
              ),
            ],
          ),
          actions: [
            TextButton(
              onPressed: () => setDialogState(() => calcKey = UniqueKey()),
              child: const Text('Сбросить'),
            ),
            TextButton(
              onPressed: () => Navigator.pop(dialogContext),
              child: const Text('Закрыть'),
            ),
          ],
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Center(
      child: FilledButton(
        onPressed: () => _open(context),
        child: const Text('Открыть модальный калькулятор'),
      ),
    );
  }
}

// 38. Реальный размер виджета: GlobalKey + currentContext.size

class MeasureCard extends StatefulWidget {
  const MeasureCard({super.key});

  @override
  State<MeasureCard> createState() => _MeasureCardState();
}

class _MeasureCardState extends State<MeasureCard> {
  final _cardKey = GlobalKey();
  double? _measured;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Container(
          key: _cardKey,
          padding: const EdgeInsets.all(20),
          decoration: BoxDecoration(
            color: Colors.indigo.shade50,
            borderRadius: BorderRadius.circular(12),
          ),
          child: const Column(
            children: [
              Text('Карточка с контентом'),
              SizedBox(height: 4),
              Text('Её высота зависит от содержимого'),
              Text('и измеряется в рантайме'),
            ],
          ),
        ),
        const SizedBox(height: 8),
        FilledButton.tonal(
          onPressed: () =>
              setState(() => _measured = _cardKey.currentContext?.size?.height),
          child: const Text('Измерить высоту'),
        ),
        const SizedBox(height: 4),
        Text(
          _measured == null
              ? 'Нажмите кнопку'
              : 'Высота: ${_measured!.toStringAsFixed(1)} логических пикселей',
          style: const TextStyle(fontWeight: FontWeight.w600),
        ),
      ],
    );
  }
}

// 39. Дублирование GlobalKey: в чём ошибка и как правильно

class DuplicateKeyDemo extends StatefulWidget {
  const DuplicateKeyDemo({super.key});

  @override
  State<DuplicateKeyDemo> createState() => _DuplicateKeyDemoState();
}

class _DuplicateKeyDemoState extends State<DuplicateKeyDemo> {
  // ОШИБКА (не повторять в проекте): один ключ на два виджета
  // final GlobalKey brokenKey = GlobalKey();
  // Column(children: [
  //   Container(key: brokenKey),   // первый — ок
  //   Container(key: brokenKey),   // второй — РАЗРУШИТ ДЕРЕВО
  // ])
  // Flutter упадёт с исключением:
  // "Duplicate keys found: if multiple widgets have the same GlobalKey..."

  // ИСПРАВЛЕНИЕ: у каждого виджета свой ключ
  final GlobalKey _keyA = GlobalKey();
  final GlobalKey _keyB = GlobalKey();
  bool _swapped = false;

  void _showErrorInfo() {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Почему так нельзя'),
        content: const Text(
          'GlobalKey должен быть уникален в рамках всего приложения в момент '
          'времени: один ключ — одно место в дереве. Если один и тот же '
          'GlobalKey передать двум виджетам, Flutter выбросит исключение '
          '"Duplicate keys found: if multiple widgets have the same '
          'GlobalKey...".\n\n'
          'Здесь ошибка оставлена закомментированной, а рабочий код использует '
          'два отдельных ключа — поэтому перестановка виджетов местами '
          'работает без падений.',
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Понятно'),
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    Widget boxA = Container(
      key: _keyA,
      height: 56,
      margin: const EdgeInsets.symmetric(vertical: 6),
      decoration: BoxDecoration(
        color: Colors.orange.shade200,
        borderRadius: BorderRadius.circular(12),
      ),
      alignment: Alignment.center,
      child: const Text('Виджет A'),
    );
    Widget boxB = Container(
      key: _keyB,
      height: 56,
      margin: const EdgeInsets.symmetric(vertical: 6),
      decoration: BoxDecoration(
        color: Colors.blue.shade200,
        borderRadius: BorderRadius.circular(12),
      ),
      alignment: Alignment.center,
      child: const Text('Виджет B'),
    );

    return Column(
      children: [
        Card(
          child: Padding(
            padding: const EdgeInsets.all(12),
            child: Column(
              children: [
                _swapped ? boxB : boxA,
                _swapped ? boxA : boxB,
              ],
            ),
          ),
        ),
        Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            FilledButton.tonal(
              onPressed: () => setState(() => _swapped = !_swapped),
              child: const Text('Поменять местами'),
            ),
            const SizedBox(width: 8),
            IconButton(
              tooltip: 'В чём была ошибка',
              onPressed: _showErrorInfo,
              icon: const Icon(Icons.info_outline),
            ),
          ],
        ),
      ],
    );
  }
}

// 40. Перенос виджета между родителями с сохранением состояния

class VideoPlayerStub extends StatefulWidget {
  const VideoPlayerStub({super.key});

  @override
  State<VideoPlayerStub> createState() => _VideoPlayerStubState();
}

class _VideoPlayerStubState extends State<VideoPlayerStub> {
  late final Timer _timer;
  int _seconds = 0;
  bool _playing = true;

  @override
  void initState() {
    super.initState();
    _timer = Timer.periodic(const Duration(seconds: 1), (_) {
      if (_playing) setState(() => _seconds++);
    });
  }

  @override
  void dispose() {
    _timer.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      color: Colors.black87,
      padding: const EdgeInsets.all(12),
      child: Row(
        children: [
          IconButton(
            onPressed: () => setState(() => _playing = !_playing),
            icon: Icon(
              _playing ? Icons.pause : Icons.play_arrow,
              color: Colors.white,
            ),
          ),
          const SizedBox(width: 8),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  'Воспроизведение: $_seconds с',
                  style: const TextStyle(color: Colors.white, fontSize: 13),
                ),
                LinearProgressIndicator(value: (_seconds % 60) / 60),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class PlayerHost extends StatefulWidget {
  const PlayerHost({super.key});

  @override
  State<PlayerHost> createState() => _PlayerHostState();
}

class _PlayerHostState extends State<PlayerHost> {
  final _playerKey = GlobalKey();
  bool _floating = false;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        if (_floating)
          Container(
            height: 90,
            margin: const EdgeInsets.only(bottom: 8),
            decoration: BoxDecoration(
              color: Colors.grey.shade200,
              borderRadius: BorderRadius.circular(12),
            ),
            alignment: Alignment.center,
            child: const Text('Плеер ушёл в плавающий режим'),
          ),
        Align(
          alignment: _floating ? Alignment.centerRight : Alignment.center,
          child: SizedBox(
            width: _floating ? 220 : double.infinity,
            // Один и тот же GlobalKey в двух разных родителях:
            // Flutter переносит элемент и State, а не пересоздаёт их
            child: VideoPlayerStub(key: _playerKey),
          ),
        ),
        const SizedBox(height: 8),
        FilledButton.tonal(
          onPressed: () => setState(() => _floating = !_floating),
          child: Text(_floating
              ? 'Вернуть в полный размер'
              : 'Свернуть в плавающее окно'),
        ),
        const SizedBox(height: 4),
        Text(
          'Секунды не сбрасываются: State пережил перенос благодаря GlobalKey',
          textAlign: TextAlign.center,
          style: TextStyle(fontSize: 12, color: Colors.grey.shade600),
        ),
      ],
    );
  }
}


41-50

<img width="1920" height="868" alt="image" src="https://github.com/user-attachments/assets/6d536a0c-7a47-4632-b8de-dbe67439ead4" />

<img width="1909" height="948" alt="image" src="https://github.com/user-attachments/assets/dcea265a-3cee-45ca-8c59-ce9e83f05f4b" />

<img width="1920" height="938" alt="image" src="https://github.com/user-attachments/assets/dea2e706-4fc1-499d-b1be-29e8a300fb96" />

<img width="1920" height="954" alt="image" src="https://github.com/user-attachments/assets/f7fb1f2f-8511-4a07-86e7-c6959787e39b" />

<img width="1913" height="934" alt="image" src="https://github.com/user-attachments/assets/a8b4778b-1869-485d-a268-be1bbcdc11cb" />

import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: Colors.indigo, useMaterial3: true),
      home: const DemoScreen(),
    );
  }
}

void _open(BuildContext context, Widget screen) {
  Navigator.push(context, MaterialPageRoute(builder: (_) => screen));
}

class DemoScreen extends StatelessWidget {
  const DemoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Блок 5: Scaffold и навигация')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          const _Section('41. Растягивающаяся шапка (SliverAppBar)'),
          Center(
            child: FilledButton(
              onPressed: () => _open(context, const CollapsingHeaderScreen()),
              child: const Text('Открыть экран профиля'),
            ),
          ),
          const _Section('42. Persistent BottomSheet (аудиоплеер)'),
          const AudioPlayerSheet(),
          const _Section('43. Две FloatingActionButton в ряд'),
          const DualFabScreen(),
          const _Section('44. Настройки: скруглённые серые секции'),
          const SettingsSections(),
          const _Section('45. AppBar с волнообразным вырезом'),
          const WaveAppBarPreview(),
          const _Section('46. Оформление заказа с закреплённым подвалом'),
          const CheckoutScreen(),
          const _Section('47. Полноэкранный загрузочный оверлей'),
          const LoadingOverlayDemo(),
          const _Section('48. Drawer с анимацией профиля'),
          Center(
            child: FilledButton(
              onPressed: () => _open(context, const DrawerDemoScreen()),
              child: const Text('Открыть экран с Drawer'),
            ),
          ),
          const _Section('49. Вложенные навигаторы в табах'),
          const NestedNavTabs(),
          const _Section('50. Итог: экран мобильного банка'),
          Center(
            child: FilledButton(
              onPressed: () => _open(context, const BankScreen()),
              child: const Text('Открыть банковский экран'),
            ),
          ),
          const SizedBox(height: 32),
        ],
      ),
    );
  }
}

class _Section extends StatelessWidget {
  final String title;
  const _Section(this.title);

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(top: 28, bottom: 8),
      child: Text(title,
          style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
    );
  }
}

// 41. CustomScrollView + SliverAppBar (открывается на весь экран)

class CollapsingHeaderScreen extends StatelessWidget {
  const CollapsingHeaderScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: CustomScrollView(
        slivers: [
          SliverAppBar(
            expandedHeight: 220,
            pinned: true, // шапка остаётся компактной полосой при скролле
            flexibleSpace: FlexibleSpaceBar(
              title: const Text('Анна Смирнова'),
              background: Container(
                decoration: const BoxDecoration(
                  gradient: LinearGradient(
                    colors: [Colors.indigo, Color(0xFF1A237E)],
                  ),
                ),
              ),
            ),
          ),
          SliverList(
            delegate: SliverChildBuilderDelegate(
              (context, i) => ListTile(
                title: Text('Запись профиля #${i + 1}'),
                subtitle: const Text('Прокрутите — шапка свернётся'),
              ),
              childCount: 25,
            ),
          ),
        ],
      ),
    );
  }
}

// 42. Панель плеера, закреплённая над BottomNavigationBar

class AudioPlayerSheet extends StatelessWidget {
  const AudioPlayerSheet({super.key});

  @override
  Widget build(BuildContext context) {
    return Card(
      clipBehavior: Clip.antiAlias,
      child: SizedBox(
        height: 320,
        child: Scaffold(
          // Свойство bottomSheet Scaffold'а — это и есть persistent-шторка:
          // панель живёт постоянно, а не появляется и исчезает
          bottomSheet: const PlayerControls(),
          appBar: AppBar(
            automaticallyImplyLeading: false,
            title: const Text('Плейлист'),
          ),
          bottomNavigationBar: BottomNavigationBar(
            currentIndex: 1,
            items: const [
              BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Медиа'),
              BottomNavigationBarItem(icon: Icon(Icons.music_note), label: 'Плеер'),
            ],
          ),
          body: ListView(
            children: const [
              ListTile(leading: Icon(Icons.audiotrack), title: Text('Трек 1')),
              ListTile(leading: Icon(Icons.audiotrack), title: Text('Трек 2')),
              ListTile(leading: Icon(Icons.audiotrack), title: Text('Трек 3')),
            ],
          ),
        ),
      ),
    );
  }
}

class PlayerControls extends StatelessWidget {
  const PlayerControls({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
      color: Theme.of(context).colorScheme.surfaceContainerHighest,
      padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
      child: Row(
        children: [
          const Icon(Icons.music_note, color: Colors.indigo),
          const SizedBox(width: 8),
          const Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              mainAxisSize: MainAxisSize.min,
              children: [
                Text('Сейчас играет: Booster',
                    style: TextStyle(fontWeight: FontWeight.w600)),
                LinearProgressIndicator(value: 0.4),
              ],
            ),
          ),
          IconButton(onPressed: () {}, icon: const Icon(Icons.skip_previous)),
          IconButton(
            onPressed: () {},
            icon: const Icon(Icons.play_circle, size: 36),
          ),
          IconButton(onPressed: () {}, icon: const Icon(Icons.skip_next)),
        ],
      ),
    );
  }
}

// 43. Две плавающие кнопки в ряд

class DualFabScreen extends StatelessWidget {
  const DualFabScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Card(
      clipBehavior: Clip.antiAlias,
      child: SizedBox(
        height: 260,
        child: Scaffold(
          appBar: AppBar(
            automaticallyImplyLeading: false,
            title: const Text('Действия'),
          ),
          floatingActionButton: Padding(
            padding: const EdgeInsets.all(12),
            child: Row(
              mainAxisSize: MainAxisSize.min,
              children: const [
                FloatingActionButton(heroTag: 'fab1', onPressed: null,
                    child: Icon(Icons.edit)),
                SizedBox(width: 16), // аккуратный отступ между кнопками
                FloatingActionButton(heroTag: 'fab2', onPressed: null,
                    child: Icon(Icons.delete_outline)),
              ],
            ),
          ),
          body: const Center(child: Text('Список документов')),
        ),
      ),
    );
  }
}

// 44. Настройки со скруглёнными серыми секциями

class SettingsSections extends StatelessWidget {
  const SettingsSections({super.key});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        SettingsGroup(title: 'Аккаунт', tiles: const [
          SettingsRow(icon: Icons.person, label: 'Профиль'),
          SettingsRow(icon: Icons.lock, label: 'Безопасность'),
        ]),
        const SizedBox(height: 12),
        SettingsGroup(title: 'Приложение', tiles: const [
          SettingsRow(icon: Icons.dark_mode, label: 'Тема'),
          SettingsRow(icon: Icons.language, label: 'Язык'),
          SettingsRow(icon: Icons.info_outline, label: 'О программе'),
        ]),
      ],
    );
  }
}

class SettingsGroup extends StatelessWidget {
  final String title;
  final List<Widget> tiles;
  const SettingsGroup({super.key, required this.title, required this.tiles});

  @override
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Padding(
          padding: const EdgeInsets.only(left: 16, bottom: 6),
          child: Text(title,
              style: const TextStyle(
                  color: Colors.grey, fontSize: 13, fontWeight: FontWeight.w600)),
        ),
        Container(
          decoration: BoxDecoration(
            color: Colors.grey.shade100,
            borderRadius: BorderRadius.circular(16),
          ),
          child: Column(children: tiles),
        ),
      ],
    );
  }
}

class SettingsRow extends StatelessWidget {
  final IconData icon;
  final String label;
  const SettingsRow({super.key, required this.icon, required this.label});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Icon(icon, color: Colors.indigo),
      title: Text(label),
      trailing: const Icon(Icons.chevron_right, color: Colors.grey),
      onTap: () {},
    );
  }
}

// 45. Волнообразная нижняя граница AppBar: shape + ShapeBorder

class WaveShape extends ShapeBorder {
  const WaveShape();

  @override
  EdgeInsetsGeometry get dimensions => EdgeInsets.zero;

  @override
  Path getOuterPath(Rect rect, {TextDirection? textDirection}) {
    final path = Path()..moveTo(0, 0);
    path.lineTo(0, rect.height - 14);
    const waves = 4;
    final waveWidth = rect.width / waves;
    for (var i = 0; i < waves; i++) {
      path.quadraticBezierTo(
        waveWidth * i + waveWidth / 2,
        rect.height - (i.isEven ? 38 : 2), // гребень волны вверх/вниз
        waveWidth * (i + 1),
        rect.height - 14,
      );
    }
    path
      ..lineTo(rect.width, 0)
      ..close();
    return path;
  }

  @override
  Path getInnerPath(Rect rect, {TextDirection? textDirection}) =>
      Path()..addRect(rect);

  @override
  void paint(Canvas canvas, Rect rect, {TextDirection? textDirection}) {}

  @override
  ShapeBorder scale(double t) => this;
}

class WaveAppBarPreview extends StatelessWidget {
  const WaveAppBarPreview({super.key});

  @override
  Widget build(BuildContext context) {
    return Material(
      color: Colors.indigo,
      shape: const WaveShape(),
      elevation: 4,
      child: Container(
        height: 110,
        alignment: Alignment.center,
        child: const Text(
          'Магазин цветов',
          style: TextStyle(color: Colors.white, fontSize: 20),
        ),
      ),
    );
  }
}

// 46. Оформление заказа: список скроллится, подвал зафиксирован

class CheckoutScreen extends StatelessWidget {
  const CheckoutScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Card(
      clipBehavior: Clip.antiAlias,
      child: SizedBox(
        height: 360,
        child: Scaffold(
          appBar: AppBar(
            automaticallyImplyLeading: false,
            title: const Text('Оформление заказа'),
          ),
          // Всё, что ниже ListView, не скроллится — панель «намертво» внизу
          bottomNavigationBar: const CheckoutFooter(),
          body: ListView(
            children: const [
              CartRow(name: 'Кофе в зернах', price: '1 490 ₽'),
              CartRow(name: 'Фильтры для кофемашины', price: '590 ₽'),
              CartRow(name: 'Термокружка', price: '1 200 ₽'),
              CartRow(name: 'Шоколад', price: '180 ₽'),
              CartRow(name: 'Молоко овсяное', price: '260 ₽'),
            ],
          ),
        ),
      ),
    );
  }
}

class CartRow extends StatelessWidget {
  final String name, price;
  const CartRow({super.key, required this.name, required this.price});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text(name),
      trailing: Text(price, style: const TextStyle(fontWeight: FontWeight.w600)),
    );
  }
}

class CheckoutFooter extends StatelessWidget {
  const CheckoutFooter({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.fromLTRB(16, 12, 16, 16),
      decoration: BoxDecoration(
        color: Colors.white,
        boxShadow: [BoxShadow(color: Colors.black.withOpacity(0.08), blurRadius: 8)],
      ),
      child: Row(
        children: [
          const Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            mainAxisSize: MainAxisSize.min,
            children: [
              Text('Итого:', style: TextStyle(color: Colors.grey)),
              Text('3 720 ₽',
                  style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
            ],
          ),
          const Spacer(),
          FilledButton.icon(
            onPressed: () {},
            icon: const Icon(Icons.payment),
            label: const Text('Оплатить'),
          ),
        ],
      ),
    );
  }
}

// 47. Полупрозрачный оверлей загрузки поверх всего экрана

class LoadingOverlayDemo extends StatefulWidget {
  const LoadingOverlayDemo({super.key});

  @override
  State<LoadingOverlayDemo> createState() => _LoadingOverlayDemoState();
}

class _LoadingOverlayDemoState extends State<LoadingOverlayDemo> {
  bool _sending = false;

  Future<void> _send() async {
    setState(() => _sending = true);
    await Future.delayed(const Duration(seconds: 2));
    if (mounted) setState(() => _sending = false);
  }

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      height: 220,
      child: Stack(
        children: [
          Card(
            child: Center(
              child: FilledButton(
                onPressed: _sending ? null : _send,
                child: const Text('Отправить данные'),
              ),
            ),
          ),
          // Сам оверлей: блокирует касания и затемняет фон
          IgnorePointer(
            ignoring: !_sending,
            child: AnimatedOpacity(
              opacity: _sending ? 1 : 0,
              duration: const Duration(milliseconds: 250),
              child: Container(
                color: Colors.black38,
                child: const Center(
                  child: Card(
                    child: Padding(
                      padding: EdgeInsets.all(24),
                      child: Column(
                        mainAxisSize: MainAxisSize.min,
                        children: [
                          CircularProgressIndicator(),
                          SizedBox(height: 12),
                          Text('Отправляем...'),
                        ],
                      ),
                    ),
                  ),
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
}

// 48. Кастомный Drawer: аватар сжимается при открытии подменю

class DrawerDemoScreen extends StatelessWidget {
  const DrawerDemoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Меню')),
      endDrawer: const Drawer(child: ProfileDrawer()),
      body: const Center(child: Text('Откройте меню (иконка справа)')),
    );
  }
}

class ProfileDrawer extends StatefulWidget {
  const ProfileDrawer({super.key});

  @override
  State<ProfileDrawer> createState() => _ProfileDrawerState();
}

class _ProfileDrawerState extends State<ProfileDrawer> {
  bool _submenuOpen = false;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        DrawerHeader(
          child: AnimatedContainer(
            duration: const Duration(milliseconds: 350),
            curve: Curves.easeInOut,
            // При открытии подменю аватар «сворачивается» в миниатюру
            width: _submenuOpen ? 56 : 110,
            height: _submenuOpen ? 56 : 110,
            alignment: Alignment.center,
            child: CircleAvatar(
              radius: _submenuOpen ? 28 : 55,
              backgroundColor: Colors.indigo.shade100,
              child: Text(_submenuOpen ? 'АС' : 'Анна',
                  style: TextStyle(
                      fontSize: _submenuOpen ? 14 : 26,
                      color: Colors.indigo,
                      fontWeight: FontWeight.bold)),
            ),
          ),
        ),
        ListTile(
          leading: const Icon(Icons.folder),
          title: const Text('Проекты'),
          trailing: Icon(_submenuOpen
              ? Icons.expand_less
              : Icons.expand_more),
          onTap: () => setState(() => _submenuOpen = !_submenuOpen),
        ),
        AnimatedCrossFade(
          duration: const Duration(milliseconds: 250),
          crossFadeState: _submenuOpen
              ? CrossFadeState.showSecond
              : CrossFadeState.showFirst,
          firstChild: const SizedBox(width: double.infinity),
          secondChild: const Padding(
            padding: EdgeInsets.only(left: 32),
            child: Column(children: [
              ListTile(dense: true, title: Text('Flutter App')),
              ListTile(dense: true, title: Text('Бэкенд')),
            ]),
          ),
        ),
      ],
    );
  }
}

// 49. Вложенные навигаторы внутри вкладок

class NestedNavTabs extends StatefulWidget {
  const NestedNavTabs({super.key});

  @override
  State<NestedNavTabs> createState() => _NestedNavTabsState();
}

class _NestedNavTabsState extends State<NestedNavTabs> {
  int _tab = 0;

  @override
  Widget build(BuildContext context) {
    return Card(
      clipBehavior: Clip.antiAlias,
      child: SizedBox(
        height: 300,
        child: Scaffold(
          body: IndexedStack(
            index: _tab,
            children: const [
              NestedTabNavigator(tabName: 'Каталог'),
              NestedTabNavigator(tabName: 'Избранное'),
            ],
          ),
          bottomNavigationBar: BottomNavigationBar(
            currentIndex: _tab,
            onTap: (i) => setState(() => _tab = i),
            items: const [
              BottomNavigationBarItem(icon: Icon(Icons.shop), label: 'Каталог'),
              BottomNavigationBarItem(icon: Icon(Icons.favorite), label: 'Избранное'),
            ],
          ),
        ),
      ),
    );
  }
}

// Каждый таб — собственный Navigator со своей историей переходов
class NestedTabNavigator extends StatelessWidget {
  final String tabName;
  const NestedTabNavigator({super.key, required this.tabName});

  @override
  Widget build(BuildContext context) {
    return Navigator(
      onGenerateRoute: (_) =>
          MaterialPageRoute(builder: (_) => TabRootPage(tabName: tabName)),
    );
  }
}

class TabRootPage extends StatelessWidget {
  final String tabName;
  const TabRootPage({super.key, required this.tabName});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        automaticallyImplyLeading: false,
        title: Text(tabName),
      ),
      body: Center(
        child: FilledButton(
          // Push уходит во внутренний Navigator таба, а не в общий
          onPressed: () => Navigator.push(
            context,
            MaterialPageRoute(builder: (_) => TabDetailPage(tabName: tabName)),
          ),
          child: const Text('Открыть внутренний экран'),
        ),
      ),
    );
  }
}

class TabDetailPage extends StatelessWidget {
  final String tabName;
  const TabDetailPage({super.key, required this.tabName});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('$tabName — детали')),
      body: const Center(child: Text('Назад — переход внутри таба')),
    );
  }
}

// 50. Итоговый экран мобильного банка (декомпозиция по виджетам)

class BankScreen extends StatelessWidget {
  const BankScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          const BankHeader(),
          Expanded(
            child: ListView(
              padding: EdgeInsets.zero,
              children: const [
                CardsPageView(),
                QuickActions(),
                SizedBox(height: 8),
                OperationsHeader(),
                OperationsList(),
                SizedBox(height: 24),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class BankHeader extends StatelessWidget {
  const BankHeader({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.only(
          top: MediaQuery.paddingOf(context).top + 8, left: 16, right: 16, bottom: 16),
      decoration: const BoxDecoration(
        gradient: LinearGradient(colors: [Colors.indigo, Color(0xFF1A237E)]),
      ),
      child: Row(
        children: [
          const CircleAvatar(
            backgroundColor: Colors.white24,
            child: Icon(Icons.person, color: Colors.white),
          ),
          const SizedBox(width: 12),
          const Expanded(
            child: Text('Мой банк',
                style: TextStyle(
                    color: Colors.white,
                    fontSize: 20,
                    fontWeight: FontWeight.bold)),
          ),
          const NotificationBell(count: 3),
        ],
      ),
    );
  }
}

class NotificationBell extends StatelessWidget {
  final int count;
  const NotificationBell({super.key, required this.count});

  @override
  Widget build(BuildContext context) {
    return Stack(
      children: [
        IconButton(
          onPressed: () {},
          icon: const Icon(Icons.notifications, color: Colors.white),
        ),
        Positioned(
          right: 6,
          top: 6,
          child: Container(
            padding: const EdgeInsets.all(4),
            decoration: const BoxDecoration(color: Colors.red, shape: BoxShape.circle),
            child: Text('$count',
                style: const TextStyle(color: Colors.white, fontSize: 10)),
          ),
        ),
      ],
    );
  }
}

class BankCardModel {
  final String title, number;
  final int balance;
  final List<Color> gradient;
  const BankCardModel(this.title, this.number, this.balance, this.gradient);
}

class CardsPageView extends StatelessWidget {
  const CardsPageView({super.key});

  static const _cards = [
    BankCardModel('Дебетовая', '•••• 4276', 128450, [Colors.indigo, Color(0xFF1A237E)]),
    BankCardModel('Кредитная', '•••• 8813', 40200, [Colors.teal, Color(0xFF004D40)]),
  ];

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      height: 170,
      child: PageView(
        controller: PageController(viewportFraction: 0.9),
        children: _cards.map((c) => BankCardWidget(card: c)).toList(),
      ),
    );
  }
}

class BankCardWidget extends StatelessWidget {
  final BankCardModel card;
  const BankCardWidget({super.key, required this.card});

  @override
  Widget build(BuildContext context) {
    return Container(
      margin: const EdgeInsets.symmetric(horizontal: 8, vertical: 8),
      padding: const EdgeInsets.all(20),
      decoration: BoxDecoration(
        gradient: LinearGradient(colors: card.gradient),
        borderRadius: BorderRadius.circular(16),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(card.title,
              style: const TextStyle(color: Colors.white70, fontSize: 13)),
          const Spacer(),
          Text('${card.balance} ₽',
              style: const TextStyle(
                  color: Colors.white, fontSize: 24, fontWeight: FontWeight.bold)),
          const SizedBox(height: 8),
          Text(card.number,
              style: const TextStyle(color: Colors.white70, letterSpacing: 2)),
        ],
      ),
    );
  }
}

class QuickActions extends StatelessWidget {
  const QuickActions({super.key});

  static const _actions = [
    (Icons.send, 'Перевод'),
    (Icons.qr_code_scanner, 'Оплата'),
    (Icons.savings, 'Накопить'),
    (Icons.receipt_long, 'История'),
  ];

  @override
  Widget build(BuildContext context) {
    return Row(
      children: _actions
          .map((a) => Expanded(child: QuickAction(icon: a.$1, label: a.$2)))
          .toList(),
    );
  }
}

class QuickAction extends StatelessWidget {
  final IconData icon;
  final String label;
  const QuickAction({super.key, required this.icon, required this.label});

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: () {},
      borderRadius: BorderRadius.circular(16),
      child: Padding(
        padding: const EdgeInsets.all(8),
        child: Column(
          children: [
            CircleAvatar(
              radius: 24,
              backgroundColor: Colors.indigo.shade50,
              child: Icon(icon, color: Colors.indigo),
            ),
            const SizedBox(height: 6),
            Text(label, style: const TextStyle(fontSize: 12)),
          ],
        ),
      ),
    );
  }
}

class OperationsHeader extends StatelessWidget {
  const OperationsHeader({super.key});

  @override
  Widget build(BuildContext context) {
    return const Padding(
      padding: EdgeInsets.fromLTRB(16, 16, 16, 4),
      child: Align(
        alignment: Alignment.centerLeft,
        child: Text('Последние операции',
            style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
      ),
    );
  }
}

class Operation {
  final int id;
  final String title, amount;
  const Operation(this.id, this.title, this.amount);
}

class OperationsList extends StatelessWidget {
  const OperationsList({super.key});

  static const _ops = [
    Operation(1, 'Кофейня «Зерно»', '-320 ₽'),
    Operation(2, 'Пополнение телефона', '-500 ₽'),
    Operation(3, 'Зарплата', '+85 000 ₽'),
    Operation(4, 'Метро', '-63 ₽'),
  ];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: _ops
          .map((op) => OperationTile(key: ValueKey(op.id), op: op))
          .toList(),
    );
  }
}

class OperationTile extends StatelessWidget {
  final Operation op;
  const OperationTile({super.key, required this.op});

  @override
  Widget build(BuildContext context) {
    return Dismissible(
      key: ValueKey(op.id), // уникальный ключ по id операции
      direction: DismissDirection.startToEnd,
      background: Container(
        color: Colors.indigo.shade100,
        alignment: Alignment.centerLeft,
        padding: const EdgeInsets.only(left: 16),
        child: const Icon(Icons.replay, color: Colors.indigo),
      ),
      // Свайп не удаляет операцию, а повторяет платёж
      confirmDismiss: (_) async {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Платёж повторён: ${op.title}')),
        );
        return false;
      },
      child: ListTile(
        leading: const CircleAvatar(
          backgroundColor: Colors.indigo,
          child: Icon(Icons.payment, color: Colors.white, size: 20),
        ),
        title: Text(op.title),
        trailing: Text(op.amount,
            style: const TextStyle(fontWeight: FontWeight.w600)),
      ),
    );
  }
}




















