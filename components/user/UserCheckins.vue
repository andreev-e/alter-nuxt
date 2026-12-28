<template>
    <div
        v-show="count"
        class="row"
    >
        <div class="col-12">
            <h2>{{ $t('CHEKINS.VISITED') }}</h2>
        </div>
        <div class="col-12">
            <checkins
                :user="user"
                @loaded="count = $event"
            />
        </div>
    </div>
</template>

<script>
    import Checkins from '../poi/Checkins.vue';

    export default {
        name: 'UserCheckins',
        components: { Checkins },
        props: {
            user: {
                type: Object,
                required: true,
            },
        },
        data() {
            return {
                count: 0,
            };
        },
    };
</script>

<style scoped>

</style>
