50 Смешанных задач

1-10

import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

// ============================================================
// 0. Демо-экран: собираем все виджеты в один список
// ============================================================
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

// ============================================================
// 1. Визитка специалиста
// ============================================================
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

// ============================================================
// 2. Плитка характеристик товара
// ============================================================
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

// ============================================================
// 3. Рейтинг звёздами
// ============================================================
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

// ============================================================
// 4. Бейдж статуса заказа
// ============================================================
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

// ============================================================
// 5. Индикатор прогресса с процентами
// ============================================================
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

// ============================================================
// 6. Цитата с декоративной линией
// ============================================================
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

// ============================================================
// 7. Карточка баланса
// ============================================================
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

// ============================================================
// 8. Элемент списка настроек с переключателем
// ============================================================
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

// ============================================================
// 9. Тег категории со счётчиком
// ============================================================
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

// ============================================================
// 10. Экран пустой выдачи
// ============================================================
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
