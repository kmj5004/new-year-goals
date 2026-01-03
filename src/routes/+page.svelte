<script lang="ts">
	import { onMount } from 'svelte';

	type Goal = {
		id: string;
		title: string;
		description: string;
		month: number; // 0-11
		type: 'daily' | 'progressive'; // 목표 타입
		dailyProgress?: { [day: string]: boolean }; // 매일 목표용
		progressiveData?: {
			// 점진적 목표용
			targetValue: number;
			currentValue: number;
			unit: string; // 예: '개', '회', 'kg', 'km'
			history: { date: string; value: number }[];
		};
	};

	let goals = $state<Goal[]>([]);
	let newGoalTitle = $state('');
	let newGoalDescription = $state('');
	let isAddingGoal = $state(false);
	let goalType = $state<'daily' | 'progressive'>('daily');
	let targetValue = $state(0);
	let unit = $state('개');
	let viewMode = $state<'today' | 'calendar'>('today'); // 새로운 뷰 모드
	
	const today = new Date();
	let selectedMonth = $state(today.getMonth());
	let selectedYear = $state(today.getFullYear());

	const months = ['1월', '2월', '3월', '4월', '5월', '6월', '7월', '8월', '9월', '10월', '11월', '12월'];
	const currentMonth = today.getMonth();
	const currentYear = today.getFullYear();
	const currentDay = today.getDate();
	const todayDateStr = getDateString(currentYear, currentMonth, currentDay);

	function getCookie(name: string): string | null {
		const value = `; ${document.cookie}`;
		const parts = value.split(`; ${name}=`);
		if (parts.length === 2) {
			return parts.pop()?.split(';').shift() || null;
		}
		return null;
	}

	function setCookie(name: string, value: string, days: number = 365) {
		const date = new Date();
		date.setTime(date.getTime() + days * 24 * 60 * 60 * 1000);
		const expires = `expires=${date.toUTCString()}`;
		document.cookie = `${name}=${value};${expires};path=/`;
	}

	onMount(() => {
		const saved = getCookie('new-year-goals');
		if (saved) {
			try {
				goals = JSON.parse(decodeURIComponent(saved));
			} catch (e) {
				console.error('Failed to parse goals from cookie', e);
			}
		}
	});

	function saveGoals() {
		setCookie('new-year-goals', encodeURIComponent(JSON.stringify(goals)), 365);
	}

	function addGoal() {
		if (!newGoalTitle.trim()) return;

		// 현재 월에만 목표 추가 가능
		const newGoal: Goal = {
			id: Date.now().toString(),
			title: newGoalTitle,
			description: newGoalDescription,
			month: currentMonth,
			type: goalType
		};

		if (goalType === 'daily') {
			newGoal.dailyProgress = {};
		} else {
			newGoal.progressiveData = {
				targetValue: targetValue,
				currentValue: 0,
				unit: unit,
				history: []
			};
		}

		goals = [...goals, newGoal];
		saveGoals();

		newGoalTitle = '';
		newGoalDescription = '';
		goalType = 'daily';
		targetValue = 0;
		unit = '개';
		isAddingGoal = false;

		// 현재 월로 이동
		selectedMonth = currentMonth;
		selectedYear = currentYear;
	}

	function toggleDay(goalId: string, dateStr: string) {
		goals = goals.map((goal) => {
			if (goal.id === goalId) {
				const newProgress = { ...goal.dailyProgress };
				newProgress[dateStr] = !newProgress[dateStr];
				return { ...goal, dailyProgress: newProgress };
			}
			return goal;
		});
		saveGoals();
	}

	function toggleTodayGoal(goalId: string) {
		toggleDay(goalId, todayDateStr);
	}

	function updateProgressiveGoal(goalId: string, newValue: number) {
		goals = goals.map((goal) => {
			if (goal.id === goalId && goal.progressiveData) {
				const updatedData = { ...goal.progressiveData };
				updatedData.currentValue = newValue;
				updatedData.history = [
					...updatedData.history,
					{ date: todayDateStr, value: newValue }
				];
				return { ...goal, progressiveData: updatedData };
			}
			return goal;
		});
		saveGoals();
	}

	function deleteGoal(goalId: string) {
		if (confirm('이 목표를 삭제하시겠습니까?')) {
			goals = goals.filter((g) => g.id !== goalId);
			saveGoals();
		}
	}

	function getDaysInMonth(year: number, month: number): number {
		return new Date(year, month + 1, 0).getDate();
	}

	function getDateString(year: number, month: number, day: number): string {
		return `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
	}

	function getProgressPercentage(goal: Goal, year: number, month: number): number {
		if (goal.type === 'daily' && goal.dailyProgress) {
			const daysInMonth = getDaysInMonth(year, month);
			const completed = Object.keys(goal.dailyProgress).filter((dateStr) => {
				const [y, m] = dateStr.split('-').map(Number);
				return y === year && m === month + 1 && goal.dailyProgress![dateStr];
			}).length;
			return Math.round((completed / daysInMonth) * 100);
		} else if (goal.type === 'progressive' && goal.progressiveData) {
			return Math.min(
				100,
				Math.round((goal.progressiveData.currentValue / goal.progressiveData.targetValue) * 100)
			);
		}
		return 0;
	}

	function getCompletedDays(goal: Goal, year: number, month: number): number {
		if (goal.type === 'daily' && goal.dailyProgress) {
			return Object.keys(goal.dailyProgress).filter((dateStr) => {
				const [y, m] = dateStr.split('-').map(Number);
				return y === year && m === month + 1 && goal.dailyProgress![dateStr];
			}).length;
		}
		return 0;
	}

	function isToday(year: number, month: number, day: number): boolean {
		return (
			today.getFullYear() === year &&
			today.getMonth() === month &&
			today.getDate() === day
		);
	}

	function isCurrentMonth(year: number, month: number): boolean {
		return year === currentYear && month === currentMonth;
	}

	function isPastMonth(year: number, month: number): boolean {
		if (year < currentYear) return true;
		if (year === currentYear && month < currentMonth) return true;
		return false;
	}

	let filteredGoals = $derived(goals.filter((g) => g.month === selectedMonth));
	let currentMonthGoals = $derived(goals.filter((g) => g.month === currentMonth));
	let todayCompletedCount = $derived(
		currentMonthGoals.filter((g) => {
			if (g.type === 'daily' && g.dailyProgress) {
				return g.dailyProgress[todayDateStr];
			} else if (g.type === 'progressive' && g.progressiveData) {
				return g.progressiveData.currentValue >= g.progressiveData.targetValue;
			}
			return false;
		}).length
	);
</script>

<div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-4 md:p-8">
	<div class="mx-auto max-w-6xl">
		<header class="mb-8 text-center">
			<h1 class="mb-2 text-4xl font-bold text-indigo-900">🎯 2026 새해 목표</h1>
			<p class="text-gray-600">
				오늘은 {currentMonth + 1}월 {currentDay}일입니다
			</p>
		</header>

		<!-- 뷰 모드 전환 버튼 -->
		<div class="mb-6 flex gap-2">
			<button
				onclick={() => (viewMode = 'today')}
				class="flex-1 rounded-lg px-6 py-3 font-semibold shadow-md transition {viewMode === 'today'
					? 'bg-indigo-600 text-white'
					: 'bg-white text-gray-700 hover:bg-gray-100'}"
			>
				📋 오늘의 목표
			</button>
			<button
				onclick={() => {
					viewMode = 'calendar';
					selectedMonth = currentMonth;
					selectedYear = currentYear;
				}}
				class="flex-1 rounded-lg px-6 py-3 font-semibold shadow-md transition {viewMode === 'calendar'
					? 'bg-indigo-600 text-white'
					: 'bg-white text-gray-700 hover:bg-gray-100'}"
			>
				📅 월별 달력
			</button>
		</div>

		{#if viewMode === 'today'}
			<!-- 오늘의 목표 뷰 -->
			<div class="mb-6">
				{#if currentMonthGoals.length === 0}
					<div class="mb-6 rounded-lg bg-white p-8 text-center shadow-lg">
						<p class="mb-4 text-xl text-gray-600">아직 설정된 목표가 없습니다</p>
						<button
							onclick={() => (isAddingGoal = true)}
							class="rounded-lg bg-indigo-600 px-6 py-3 font-semibold text-white shadow-md transition hover:bg-indigo-700"
						>
							+ 첫 목표 추가하기
						</button>
					</div>
				{:else}
					<div class="mb-6 rounded-lg bg-white p-6 shadow-lg">
						<h2 class="mb-2 text-2xl font-bold text-gray-800">오늘의 목표를 달성하셨나요?</h2>
						<p class="mb-4 text-gray-600">
							{todayCompletedCount} / {currentMonthGoals.length}개 완료
						</p>
						<div class="h-3 w-full overflow-hidden rounded-full bg-gray-200">
							<div
								class="h-full bg-gradient-to-r from-green-400 to-green-600 transition-all duration-500"
								style="width: {currentMonthGoals.length > 0
									? (todayCompletedCount / currentMonthGoals.length) * 100
									: 0}%"
							></div>
						</div>
					</div>

					<div class="space-y-4">
						{#each currentMonthGoals as goal (goal.id)}
							{@const monthProgress = getProgressPercentage(goal, currentYear, currentMonth)}

							{#if goal.type === 'daily'}
								{@const isCompleted = goal.dailyProgress?.[todayDateStr]}
								<div
									class="overflow-hidden rounded-lg border-2 bg-white shadow-lg transition-all hover:shadow-xl {isCompleted
										? 'border-green-500'
										: 'border-gray-200'}"
								>
									<div class="p-6">
										<div class="mb-4 flex items-start justify-between">
											<div class="flex-1">
												<div class="mb-1 flex items-center gap-2">
													<span class="rounded bg-blue-100 px-2 py-1 text-xs font-semibold text-blue-700"
														>매일 목표</span
													>
												</div>
												<h3 class="mb-1 text-2xl font-bold text-gray-800">{goal.title}</h3>
												{#if goal.description}
													<p class="text-gray-600">{goal.description}</p>
												{/if}
											</div>
											<button
												onclick={() => deleteGoal(goal.id)}
												class="ml-4 text-red-500 transition hover:text-red-700"
												title="삭제"
											>
												🗑️
											</button>
										</div>

										<div class="mb-4">
											<div class="mb-2 flex items-center justify-between text-sm">
												<span class="text-gray-600">이번 달 진행률</span>
												<span class="font-semibold text-indigo-600">{monthProgress}%</span>
											</div>
											<div class="h-2 w-full overflow-hidden rounded-full bg-gray-200">
												<div
													class="h-full bg-indigo-600 transition-all duration-500"
													style="width: {monthProgress}%"
												></div>
											</div>
										</div>

										<button
											onclick={() => toggleTodayGoal(goal.id)}
											class="w-full rounded-lg py-4 text-xl font-bold transition-all {isCompleted
												? 'bg-green-500 text-white hover:bg-green-600'
												: 'bg-gray-100 text-gray-700 hover:bg-gray-200'}"
										>
											{#if isCompleted}
												✅ 오늘 목표 달성!
											{:else}
												⭕ 오늘 목표 달성하기
											{/if}
										</button>
									</div>
								</div>
							{:else if goal.type === 'progressive' && goal.progressiveData}
								{@const isCompleted =
									goal.progressiveData.currentValue >= goal.progressiveData.targetValue}
								{@const progressData = goal.progressiveData}
								<div
									class="overflow-hidden rounded-lg border-2 bg-white shadow-lg transition-all hover:shadow-xl {isCompleted
										? 'border-green-500'
										: 'border-gray-200'}"
								>
									<div class="p-6">
										<div class="mb-4 flex items-start justify-between">
											<div class="flex-1">
												<div class="mb-1 flex items-center gap-2">
													<span
														class="rounded bg-purple-100 px-2 py-1 text-xs font-semibold text-purple-700"
														>점진적 목표</span
													>
												</div>
												<h3 class="mb-1 text-2xl font-bold text-gray-800">{goal.title}</h3>
												{#if goal.description}
													<p class="text-gray-600">{goal.description}</p>
												{/if}
											</div>
											<button
												onclick={() => deleteGoal(goal.id)}
												class="ml-4 text-red-500 transition hover:text-red-700"
												title="삭제"
											>
												🗑️
											</button>
										</div>

										<div class="mb-4">
											<div class="mb-2 flex items-center justify-between">
												<span class="text-sm text-gray-600">현재 진행</span>
												<span class="text-2xl font-bold text-indigo-600">
													{progressData.currentValue} / {progressData.targetValue}
													{progressData.unit}
												</span>
											</div>
											<div class="h-3 w-full overflow-hidden rounded-full bg-gray-200">
												<div
													class="h-full bg-gradient-to-r from-purple-500 to-indigo-600 transition-all duration-500"
													style="width: {monthProgress}%"
												></div>
											</div>
											<div class="mt-1 text-right text-xs text-gray-500">{monthProgress}%</div>
										</div>

										{#if !isCompleted}
											<div class="mb-4 rounded-lg bg-gray-50 p-4">
												<label class="mb-2 block text-sm font-semibold text-gray-700">
													현재 기록 업데이트
												</label>
												<div class="flex gap-2">
													<input
														type="number"
														value={progressData.currentValue}
														onchange={(e) =>
															updateProgressiveGoal(goal.id, Number(e.currentTarget.value))}
														class="flex-1 rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none"
														min="0"
														max={progressData.targetValue}
													/>
													<span
														class="flex items-center rounded-lg bg-gray-200 px-4 text-gray-700"
													>
														{progressData.unit}
													</span>
												</div>
											</div>
										{:else}
											<div
												class="rounded-lg bg-gradient-to-r from-green-400 to-green-600 py-4 text-center text-xl font-bold text-white"
											>
												🎉 목표 달성 완료!
											</div>
										{/if}
									</div>
								</div>
							{/if}
						{/each}
					</div>

					{#if !isAddingGoal}
						<button
							onclick={() => (isAddingGoal = true)}
							class="mt-6 w-full rounded-lg bg-indigo-600 px-6 py-3 font-semibold text-white shadow-md transition hover:bg-indigo-700"
						>
							+ 목표 추가하기
						</button>
					{/if}
				{/if}

				{#if isAddingGoal}
					<div class="mt-6 rounded-lg bg-white p-6 shadow-lg">
						<h3 class="mb-4 text-xl font-semibold text-gray-800">
							{months[currentMonth]} 목표 추가
						</h3>

						<!-- 목표 타입 선택 -->
						<div class="mb-4">
							<label class="mb-2 block text-sm font-semibold text-gray-700">목표 타입</label>
							<div class="flex gap-2">
								<button
									onclick={() => (goalType = 'daily')}
									class="flex-1 rounded-lg border-2 px-4 py-2 font-semibold transition {goalType ===
									'daily'
										? 'border-blue-500 bg-blue-50 text-blue-700'
										: 'border-gray-300 bg-white text-gray-700 hover:bg-gray-50'}"
								>
									📅 매일 목표
								</button>
								<button
									onclick={() => (goalType = 'progressive')}
									class="flex-1 rounded-lg border-2 px-4 py-2 font-semibold transition {goalType ===
									'progressive'
										? 'border-purple-500 bg-purple-50 text-purple-700'
										: 'border-gray-300 bg-white text-gray-700 hover:bg-gray-50'}"
								>
									📈 점진적 목표
								</button>
							</div>
							<p class="mt-1 text-xs text-gray-500">
								{#if goalType === 'daily'}
									매일 체크하는 목표 (예: 매일 운동하기, 독서하기)
								{:else}
									점진적으로 달성하는 목표 (예: 풀업 10개, 푸쉬업 50개)
								{/if}
							</p>
						</div>

						<input
							type="text"
							bind:value={newGoalTitle}
							placeholder={goalType === 'daily' ? '매일 운동하기' : '풀업 10개 성공하기'}
							class="mb-3 w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none"
						/>

						{#if goalType === 'progressive'}
							<div class="mb-3 flex gap-2">
								<input
									type="number"
									bind:value={targetValue}
									placeholder="목표 값"
									class="flex-1 rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none"
									min="1"
								/>
								<input
									type="text"
									bind:value={unit}
									placeholder="단위"
									class="w-24 rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none"
								/>
							</div>
						{/if}

						<textarea
							bind:value={newGoalDescription}
							placeholder="목표 설명 (선택사항)"
							class="mb-4 w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none"
							rows="3"
						></textarea>
						<div class="flex gap-2">
							<button
								onclick={addGoal}
								class="flex-1 rounded-lg bg-indigo-600 px-4 py-2 font-semibold text-white transition hover:bg-indigo-700"
							>
								추가
							</button>
							<button
								onclick={() => {
									isAddingGoal = false;
									newGoalTitle = '';
									newGoalDescription = '';
									goalType = 'daily';
									targetValue = 0;
									unit = '개';
								}}
								class="flex-1 rounded-lg bg-gray-300 px-4 py-2 font-semibold text-gray-700 transition hover:bg-gray-400"
							>
								취소
							</button>
						</div>
					</div>
				{/if}
			</div>
		{:else}
			<!-- 달력 뷰 (기존 코드) -->
			<div class="mb-6 flex items-center justify-center gap-4">
				<button
					onclick={() => {
						if (selectedMonth === 0) {
							selectedMonth = 11;
							selectedYear--;
						} else {
							selectedMonth--;
						}
					}}
					class="rounded-lg bg-white px-4 py-2 font-semibold text-gray-700 shadow-md transition hover:bg-gray-100"
				>
					◀
				</button>
				<div class="text-2xl font-bold text-indigo-900">
					{selectedYear}년 {months[selectedMonth]}
				</div>
				<button
					onclick={() => {
						if (selectedMonth === 11) {
							selectedMonth = 0;
							selectedYear++;
						} else {
							selectedMonth++;
						}
					}}
					class="rounded-lg bg-white px-4 py-2 font-semibold text-gray-700 shadow-md transition hover:bg-gray-100"
				>
					▶
				</button>
			</div>

		{#if isPastMonth(selectedYear, selectedMonth) && filteredGoals.length > 0}
			<div class="mb-6 rounded-lg bg-gradient-to-r from-purple-500 to-pink-500 p-6 text-white shadow-xl">
				<h2 class="mb-4 text-2xl font-bold">📊 {selectedYear}년 {months[selectedMonth]} 결산</h2>
				<div class="space-y-3">
					{#each filteredGoals as goal}
						{@const completedDays = getCompletedDays(goal, selectedYear, selectedMonth)}
						{@const totalDays = getDaysInMonth(selectedYear, selectedMonth)}
						{@const percentage = getProgressPercentage(goal, selectedYear, selectedMonth)}
						<div class="rounded-lg bg-white/20 p-4 backdrop-blur-sm">
							<h3 class="mb-2 text-lg font-semibold">{goal.title}</h3>
							<div class="flex items-center justify-between text-sm">
								<span>{completedDays}일 / {totalDays}일 달성</span>
								<span class="text-lg font-bold">
									{percentage >= 80 ? '🏆' : percentage >= 60 ? '🎉' : percentage >= 40 ? '👍' : '💪'}
									{percentage}%
								</span>
							</div>
						</div>
					{/each}
				</div>
			</div>
		{/if}

		<div class="mb-6">
			{#if isCurrentMonth(selectedYear, selectedMonth)}
				{#if !isAddingGoal}
					<button
						onclick={() => (isAddingGoal = true)}
						class="w-full rounded-lg bg-indigo-600 px-6 py-3 font-semibold text-white shadow-md transition hover:bg-indigo-700"
					>
						+ 이번 달 목표 추가
					</button>
				{:else}
					<div class="rounded-lg bg-white p-6 shadow-lg">
						<h3 class="mb-4 text-xl font-semibold text-gray-800">
							{months[currentMonth]} 목표 추가
						</h3>
						<input
							type="text"
							bind:value={newGoalTitle}
							placeholder="목표 제목 (예: 매일 운동하기)"
							class="mb-3 w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none"
						/>
						<textarea
							bind:value={newGoalDescription}
							placeholder="목표 설명 (선택사항)"
							class="mb-4 w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-indigo-500 focus:outline-none"
							rows="3"
						></textarea>
						<div class="flex gap-2">
							<button
								onclick={addGoal}
								class="flex-1 rounded-lg bg-indigo-600 px-4 py-2 font-semibold text-white transition hover:bg-indigo-700"
							>
								추가
							</button>
							<button
								onclick={() => {
									isAddingGoal = false;
									newGoalTitle = '';
									newGoalDescription = '';
								}}
								class="flex-1 rounded-lg bg-gray-300 px-4 py-2 font-semibold text-gray-700 transition hover:bg-gray-400"
							>
								취소
							</button>
						</div>
					</div>
				{/if}
			{:else}
				<div class="rounded-lg bg-gray-100 p-6 text-center shadow-md">
					<p class="text-gray-600">
						{#if isPastMonth(selectedYear, selectedMonth)}
							⏱️ 지난 달의 목표는 추가할 수 없습니다
						{:else}
							🔮 미래의 목표는 해당 월이 되면 추가할 수 있습니다
						{/if}
					</p>
				</div>
			{/if}
		</div>

		{#if filteredGoals.length === 0}
			<div class="rounded-lg bg-white p-12 text-center shadow-lg">
				<p class="text-xl text-gray-500">
					{months[selectedMonth]}에 설정된 목표가 없습니다. 목표를 추가해보세요! 🌟
				</p>
			</div>
		{:else}
			<div class="space-y-6">
				{#each filteredGoals as goal (goal.id)}
					{@const daysInMonth = getDaysInMonth(selectedYear, selectedMonth)}
					<div class="rounded-lg bg-white p-6 shadow-lg transition hover:shadow-xl">
						<div class="mb-4 flex items-start justify-between">
							<div class="flex-1">
								<h3 class="mb-1 text-2xl font-bold text-gray-800">{goal.title}</h3>
								{#if goal.description}
									<p class="text-gray-600">{goal.description}</p>
								{/if}
							</div>
							<button
								onclick={() => deleteGoal(goal.id)}
								class="ml-4 text-red-500 transition hover:text-red-700"
								title="삭제"
							>
								🗑️
							</button>
						</div>

						<div class="mb-4">
							<div class="mb-2 flex items-center justify-between">
								<span class="text-sm font-semibold text-gray-700">
									{getCompletedDays(goal, selectedYear, selectedMonth)}일 / {daysInMonth}일 달성
								</span>
								<span class="text-sm font-semibold text-indigo-600"
									>{getProgressPercentage(goal, selectedYear, selectedMonth)}%</span
								>
							</div>
							<div class="h-2 w-full overflow-hidden rounded-full bg-gray-200">
								<div
									class="h-full bg-indigo-600 transition-all duration-500"
									style="width: {getProgressPercentage(goal, selectedYear, selectedMonth)}%"
								></div>
							</div>
						</div>

						<div class="grid grid-cols-7 gap-2">
							{#each Array(daysInMonth) as _, day}
								{@const dateStr = getDateString(selectedYear, selectedMonth, day + 1)}
								{@const isCompleted = goal.dailyProgress[dateStr]}
								{@const isTodayDate = isToday(selectedYear, selectedMonth, day + 1)}
								<button
									onclick={() => toggleDay(goal.id, dateStr)}
									class="flex aspect-square flex-col items-center justify-center rounded-lg border-2 p-2 transition-all {isCompleted
										? 'border-green-500 bg-green-50'
										: isTodayDate
											? 'border-indigo-400 bg-indigo-50'
											: 'border-gray-300 bg-white hover:border-indigo-300'}"
									title={`${selectedMonth + 1}월 ${day + 1}일`}
								>
									<span class="text-xs font-semibold text-gray-700">{day + 1}</span>
									<span class="mt-1 text-lg">
										{#if isCompleted}
											✅
										{:else if isTodayDate}
											🎯
										{:else}
											⭕
										{/if}
									</span>
								</button>
							{/each}
						</div>
					</div>
				{/each}
			</div>
		{/if}
	{/if}

		<footer class="mt-12 text-center text-sm text-gray-600">
			<p>💪 매일 꾸준히 실천하세요!</p>
		</footer>
	</div>
</div>
