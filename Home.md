# Опис алгоритму роботи
## File generation
1. Запускається 3 таски, які пишуть дані у `ConcurrentStack`
2. Запускається 1 таска, яка бере дані із п1 і записує дані у файл
## File sorting
Сортування складається із опрацювання трьох рівнів даних, які опрацьовуються у 3-х операціях відповідно.
`ReadSourceFileOperation`, `CreateChunkFilesOperation`, `MergeChunksOperation`

1. `ReadSourceFileOperation` - вичитує дані із вихідного файлу по одному рядку і складає їх у канал даних (`_sourceFileChannel`)
2. Створюємо _n_ `CreateChunkFilesOperation`, де _n_ = к-сть процесорів - 1. Ці операції вичитують дані із п1, сортують, пишуть відсортовані дані на диск і записують інформацію про ці файли у канал (`_chunksChannel`)
3. Після того як завершились операції із п2. Вичитуємо дані із `_chunksChannel` і стартуємо операції `MergeChunksOperation` до того моменту коли не залишиться 1 файл. `MergeChunksOperation` - бере дані із 2 відсортованих файлів, записуєї їх в один файл, видаляє 2 попередінх файли, записує фінальний файл на диск і в `_chunksChannel`

За запуск і створення операцій відповідають `OperationsManager` і `OperationsFactory`

Схема роботи сортування файлів:
![Схема роботи сортування файлів](https://github.com/maksgithub/FileGenerator/blob/master/FileGen.png)



