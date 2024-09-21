
        List<Integer> integerList = new ArrayList<>();
        integerList.add(3);
        integerList.add(4);
        integerList.add(1);
        integerList.add(2);
        integerList.add(2);
        integerList.add(6);
        integerList.add(10);
        var peek = integerList.stream().peek(z -> System.out.println(++z)).collect(Collectors.toList());
        System.out.println(peek);

        // Using forEachOrdered(Consumer action), with parallel forEach not make sure that sequence
        Stream.of("AAA","BBB","CCC").parallel().forEach(s->System.out.println("Output:"+s));
        Stream.of("AAA","BBB","CCC").parallel().forEachOrdered(s->System.out.println("Output:"+s));

        //dropWhile xoá tất cả value matches với điều kiện,
        //cho đến khi giá trị đầu tiên không thoả điều kiện, thì những cái sau đó dù matches vẫn giữ lại.
        Stream<Integer> streamDropWhile = Stream.of(3, 4, 4, 4, 5, 6, 7, 8, 9, 10);
        var dropWhile = streamDropWhile.dropWhile(st -> (st / 4 == 1)).toList();
        System.out.println("dropWhile: " + dropWhile);

        //takeWhile otherwise dropWhile, chạy điều kiện đúng cho đến khi sai thì dừng lại luôn, dù sau đó có điều kiện đúng
        Stream<Integer> streamTakeWhile = Stream.of(3, 4, 4, 4, 5, 6, 7, 8, 9, 10);
        var takeWhile = streamTakeWhile.takeWhile(st -> (st / 4 == 1)).toList();
        System.out.println("takeWhile: " + takeWhile);

        //FlatMap
        List<List<String>> lists = new ArrayList<>();
        lists.add(List.of("a", "b"));
        lists.add(List.of("c", "d"));
        lists.add(List.of("e", "f"));
        System.out.println("lists: " + lists);
        var flatMap = lists.stream().flatMap(l -> l.stream()).collect(Collectors.toList());
        var flatMapJoining = lists.stream().flatMap(l -> l.stream()).collect(Collectors.joining());
        System.out.println("flatMap: " + flatMap);
        System.out.println("flatMapJoining: " + flatMapJoining);

        //averagingInt
        var averagingInt = integerList.stream().collect(Collectors.averagingInt(in -> in.intValue()));
        System.out.println("averagingInt: " + averagingInt);

        //summarizingInt IntSummaryStatistics{count=4, sum=10, min=1, average=2.500000, max=4}
        var summarizingInt = integerList.stream().collect(Collectors.summarizingInt(in -> in.intValue()));
        System.out.println("summarizingInt: " + summarizingInt);

        //maxBy/minBy
        var maxBy = integerList.stream().collect(Collectors.maxBy(Comparator.naturalOrder()));
        System.out.println("maxBy: " + maxBy);

        //groupBy
        int i = 0;
        var groupBy = integerList.stream().collect(Collectors.groupingBy(integer -> integer, Collectors.toSet()));
        System.out.println("groupBy: " + groupBy);
        System.out.println("groupBy Class: " + groupBy.getClass());

        TreeMap<Integer, Set<Integer>> stringIntegerTreeMap = new TreeMap<>(groupBy);
        System.out.println("sort groupBy: " + stringIntegerTreeMap.keySet().stream()
                .collect(Collectors.toMap(key -> key, key -> stringIntegerTreeMap.get(key))));
        Map<Integer, Integer> integerIntegerMap = new HashMap<>();
        integerIntegerMap.put(2,2);
        integerIntegerMap.put(1,1);
        integerIntegerMap.put(5,4);
        integerIntegerMap.put(7,1);
        integerIntegerMap.put(3,1);
        integerIntegerMap.put(9,1);

        System.out.println(integerIntegerMap.entrySet().stream()
                .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue)));
        SortedMap sortedMap = new TreeMap(integerIntegerMap);
        System.out.println("sortedMap: " + sortedMap);
        //entrySet get key-value 1 index
        for(Map.Entry<Integer, Integer> entry : integerIntegerMap.entrySet()) {
           System.out.println("EntrySet Key :" + entry.getKey());
           System.out.println("EntrySet Value :" + entry.getValue());
        }

        //Partition separate list to 2 key false, true, container value matches condition
        var partition = integerList.stream().collect(Collectors.partitioningBy(v -> v > 4));
        System.out.println("Partition: " + partition);
        partition.get(true).forEach(System.out::println);
        System.out.println("Partition: " + partition.get(true));
    